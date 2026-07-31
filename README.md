# sockets.

A disposable, end-to-end encrypted chat for two people. No accounts, no history, nothing stored after you leave. Agree on a secret word out loud, both type it, talk, close the tab — it's like it never happened.

**Live:** https://sockets.chat

## How it works

- Both people type the same secret word (or share a generated room code).
- The browser runs the word through **PBKDF2 (100k iterations, SHA-256)** and derives 64 bytes: 32 bytes become an **AES-256-GCM** key, 12 bytes become the room's address in Firebase Realtime Database.
- Messages are encrypted client-side before sending; the server only ever holds ciphertext, and each message is deleted seconds after delivery.
- Rooms are capped at two people and **dissolve completely when the last person leaves**, enforced server-side via Firebase `onDisconnect`, so it works even on crashes.
- A **panic button** (or Esc) replaces the screen on both sides with a convincing fake "No internet" page; a nearly invisible link brings the chat back.
- Sessions survive a page refresh (per-tab `sessionStorage`) but die with the tab. Panic wipes the session so refreshing the fake page lands on the lobby, not the chat.

## The single-file philosophy

The entire app is one HTML file: markup, styles, crypto, realtime logic. Deployment is drag-and-drop. This is a deliberate constraint — it keeps the codebase auditable in one sitting, which matters for a tool asking users to trust its cryptography.

## Security design — and what I got wrong first

This project went through several security iterations, kept here honestly because the mistakes are the interesting part.

**v1: the key was the address.** The room code encrypted messages *and* was used, nearly verbatim, as the database path. Anyone who could list the database could read the paths, reconstruct the codes, derive the keys, and decrypt everything. Fix: derive the path from a hash so it reveals nothing about the key.

**v2: fast hash, cheap guessing.** The path became SHA-256 of the code — better, but SHA-256 is fast, so an attacker could probe guessed words at millions per second. Fix: derive *both* key and path from one PBKDF2 run (100k iterations), making every guess expensive.

**Low-entropy words.** Secret words can be as short as 3 characters — a deliberate product decision favouring zero-friction entry. With any derivation scheme, short words are enumerable, so this is a documented trade-off rather than a solved problem: the UI and the security page both push users toward longer, unusual words, and the security page states plainly that short words can be found.

**Race conditions.** Two people connecting simultaneously with `set()` clobbered each other's presence — fixed with `update()`. A client-clock `startAt()` filter silently dropped messages when a phone's clock drifted — fixed with server timestamps plus a 60-second tolerance window.

**Panic asymmetry.** The panic page cleared the session only on the side that pressed the button; the partner's side could be refreshed back into the chat, defeating the feature. Fixed by clearing on panic-page display on both sides.

**Stale presence.** A late `onDisconnect` from a pre-refresh connection could delete a live user's presence entry, leaving the partner's UI stuck on "Alone". Fixed with presence self-healing: each client watches its own entry and re-asserts it if removed while still connected.

## Threat model (honest version)

| Protected against | Not protected against |
|---|---|
| Server/database reading messages (ciphertext only) | Weak, guessable secret words |
| Database enumeration revealing keys (hashed paths, slow derivation) | Whoever controls the deployment serving modified code |
| Residual data after chats end (full room dissolution) | Connection metadata (IPs, timing) visible to infrastructure |
| Shoulder-surfing (panic page) | Forensic inspection of a device |
| Message loss from clock drift | A malicious partner screenshotting the chat |

Browser-delivered E2E encryption always carries the "trust the served code" caveat — that's why this repo is public.

## Stack

Single HTML file · Vanilla JS · WebCrypto (PBKDF2, AES-GCM) · Firebase Realtime Database · Plus Jakarta Sans / IBM Plex Mono · Deployed on Vercel

## Deploy your own

1. Create a Firebase project with a Realtime Database; paste your config into `index.html`.
2. Publish `firebase-rules.json` as the database rules (blocks room enumeration, validates and size-caps every write).
3. Optionally enable Firebase App Check bound to your domain.
4. Import the repo into Vercel (framework: Other) and deploy.

## License

MIT
