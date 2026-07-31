# sockets. — Complete Project Documentation

## What It Is

A disposable, end-to-end encrypted chat for two people. No accounts, no history, nothing stored after you leave. Agree on a secret word, both type it, talk, close the tab — it's like it never happened.

---

## Tech Stack

| Layer | Technology | Role |
|-------|-----------|------|
| Frontend | HTML + CSS + Vanilla JavaScript (single file) | The entire app |
| Messaging | Firebase Realtime Database | Relays encrypted messages for ~3 seconds |
| Encryption | Web Crypto API | AES-256-GCM encryption client-side |
| Key Derivation | PBKDF2 (100,000 iterations, SHA-256) | Derives key from room code/secret word |
| Hosting | Vercel (static) | Serves the HTML file |
| Fonts | Plus Jakarta Sans + IBM Plex Mono | UI + code/timestamps |

---

## How It Works

### Connection Flow

1. User enters a secret word (or generates a room code)
2. Browser runs PBKDF2 (100k iterations, SHA-256) on the word → derives 64 bytes
   - First 32 bytes → AES-256-GCM encryption key
   - Next 12 bytes → hex-encoded to form the Firebase room path
3. The word/code NEVER leaves the browser
4. Room is created in Firebase at the hashed path
5. Both users' browsers subscribe to the same Firebase path
6. Messages are encrypted client-side → sent as ciphertext → receiver decrypts

### Message Flow

```
User types "hello"
    ↓
Browser encrypts with AES-GCM (random IV + derived key)
    ↓
Writes to Firebase: { sender: "id", data: "base64_ciphertext", ts: server_timestamp }
    ↓
Firebase pushes to the other browser instantly (~50ms)
    ↓
Other browser decrypts → shows "hello"
    ↓
Both sides DELETE the message from Firebase within 3 seconds
```

### What Firebase Sees

```json
{
  "sender": "u1kx8f2nab",
  "data": "dGhpcyBpcyBlbmNyeXB0ZWQgZ2liYmVyaXNo...",
  "ts": 1721234567890
}
```

No names, no IPs, no readable text. And it's gone in 3 seconds.

---

## Entry Modes (3 tabs)

### 1. Create (default)
- Generates random room code: `XXXX-XXXX-XXXX-XXXX`
- Shows code with copy buttons (code + link)
- Host stays on screen until partner joins or clicks "Enter Chat"
- Regenerate icon available after first generation

### 2. Join
- Enter a room code someone shared
- Checks if room exists + 2-person cap

### 3. Secret Word
- Both people type the same word (3-64 chars, no spaces, case-sensitive)
- First person in creates room, second joins
- Same word = same room = same encryption key, forever
- Info tooltip explains the rules

---

## Features

### Panic System
- PANIC button visible in chat + Esc keyboard shortcut
- Triggers on BOTH sides simultaneously (synced via Firebase `/panic` flag)
- Shows full-screen overlay mimicking Chrome proxy error:
  - "No internet" heading
  - "There is something wrong with the proxy server..."
  - "Try:" ← Easter egg (clickable, returns to empty chat)
  - `ERR_PROXY_CONNECTION_FAILED`
- Messages deleted from Firebase + cleared from DOM
- Each person clicks "Try:" individually to return

### Auto-Delete (30 seconds)
- Toggle in settings popover (click wordmark)
- Synced to both users via Firebase `/settings/autoDelete`
- Messages fade out after 30 seconds (opacity animation)

### Activity Popover
- Click the status dot area
- Shows: Log (timestamped join/leave events) + Status ("You are alone in the room" / "Connected")

### Settings Popover
- Click the "sockets." wordmark
- Contains: Auto-delete toggle + Leave to lobby button

### Alone Detection
- Status shows "Alone" with grey dot when no one else is in room
- 60-second timer: if still alone, shows "Still alone. Double-check your word matches exactly."
- When partner leaves: "You're alone. The room will close when you leave."
- Dot flashes red on events (join/leave)

### Emoji Picker
- Smiley button next to send
- 4 categories: smileys, hands/symbols, nature, food
- Scrollable grid, inserts into message input

### Status Dot
- Grey = alone
- Green (pulsing) = connected
- Red flash = event notification

---

## Security Design

### What's Protected
- Message content (AES-256-GCM encrypted, server only sees ciphertext)
- Room identity (Firebase path is PBKDF2-derived, can't reverse to get the code)
- Browser history (share links use `#fragment`, never sent to server)
- Persistence (messages self-delete after delivery, rooms dissolve when empty)

### What's NOT Protected
- Connection metadata (Firebase/Google sees IPs and connection timing)
- Short secret words (enumerable with brute force despite PBKDF2)
- The hosting party (whoever deploys could theoretically swap the JS)
- Someone with physical access to your unlocked device mid-chat

### Security Decisions & What We Got Wrong

**v1: Key = Path.** Room code was used as both the encryption key AND the Firebase path. Anyone listing the database could reconstruct codes and decrypt. Fix: derive the path separately (now via PBKDF2) so it reveals nothing about the key.

**v2: Clock skew.** Client-clock `startAt()` filter dropped messages when phones drifted. Fix: Server timestamps + 60s tolerance.

**v3: ICE race condition.** (WebRTC era) Candidates arrived before remote description was set. Fix: Switched to Firebase-only messaging.

**v4: `await` in non-async functions.** Crashed the entire JS silently — no buttons worked. Fix: Cached room path variable.

---

## Firebase Configuration

### Config (in index.html)
```javascript
const firebaseConfig = {
  apiKey: "AIzaSyCNBovXwqk9vK3P1Z6NR5ZYbvXr6OE0-wY",
  authDomain: "sockets-f3e0e.firebaseapp.com",
  databaseURL: "https://sockets-f3e0e-default-rtdb.europe-west1.firebasedatabase.app",
  projectId: "sockets-f3e0e",
  storageBucket: "sockets-f3e0e.firebasestorage.app",
  messagingSenderId: "388216485101",
  appId: "1:388216485101:web:9e4c6e33540296ce3d48e4"
};
```

### Security Rules (firebase-rules.json)
```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "chatrooms": {
      "$room": {
        ".read": true,
        ".write": true,
        "messages": {
          ".indexOn": "ts",
          "$msg": {
            ".validate": "newData.hasChildren(['sender', 'data', 'ts'])",
            "sender": { ".validate": "newData.isString() && newData.val().length < 40" },
            "data": { ".validate": "newData.isString() && newData.val().length < 8192" },
            "ts": { ".validate": "newData.isNumber()" }
          }
        },
        "presence": {
          "$uid": {
            ".validate": "newData.hasChildren(['name', 'online', 'ts'])",
            "name": { ".validate": "newData.isString() && newData.val().length <= 20" },
            "online": { ".validate": "newData.isBoolean()" },
            "ts": { ".validate": "newData.isNumber()" }
          }
        },
        "settings": {
          "autoDelete": { ".validate": "newData.isBoolean()" }
        },
        "panic": {
          ".validate": "newData.hasChildren(['triggered', 'ts'])",
          "triggered": { ".validate": "newData.isBoolean()" },
          "ts": { ".validate": "newData.isNumber()" }
        }
      }
    }
  }
}
```

---

## Design System: "Soft Card Minimal"

| Property | Value |
|----------|-------|
| Background | #f5f5f3 (warm off-white) |
| Cards | #ffffff, radius 24px, shadow 0 8px 28px rgba(28,31,35,.08) |
| Ink (text/buttons) | #1c1f23 |
| Muted | #9aa0a6 |
| Accent (orange dot) | #f5853f |
| Green (online) | #3aa26b |
| Danger (panic/red) | #c94f38 |
| Fields | #efefec |
| Primary font | Plus Jakarta Sans (400, 600, 700) |
| Mono font | IBM Plex Mono (codes, timestamps) |
| Buttons | Pill shape (radius 999px) |
| Interactions | scale(.985) on press, fadeIn 6px translateY |
| Focus | 2px ink outline, 2px offset |
| Motion | Respects prefers-reduced-motion |

---

## File Structure

```
/
├── index.html          — The entire app (HTML + CSS + JS)
├── security.html       — "How it works" transparency page
├── legal.html          — Privacy policy & terms of use
├── README.md           — GitHub readme (portfolio piece)
└── firebase-rules.json — Database security rules (apply in Firebase Console)
```

---

## Deployment Steps

### Prerequisites
- GitHub account
- Vercel account (free)
- Firebase project (already created: sockets-f3e0e)

### Steps

1. **Create GitHub repo** → name it `sockets`
2. **Add files** → `index.html`, `security.html`, `legal.html`, `README.md` in root
3. **Apply Firebase rules** → Firebase Console → Realtime Database → Rules → paste `firebase-rules.json` → Publish
4. **Connect to Vercel** → vercel.com → New Project → Import GitHub repo → Framework: Other → Deploy
5. **(Optional) Custom domain** → Vercel Settings → Domains → Add your domain → Update DNS

### That's it. Live in under 5 minutes.

---

## Architecture Diagram

```
[Browser A]                    [Firebase RTDB]                [Browser B]
    |                               |                              |
    |-- presence: online ---------->|                              |
    |                               |------- presence: online ---->|
    |                               |<------ presence: online -----|
    |<------ presence: online ------|                              |
    |                               |                              |
    |-- encrypt("hello") ---------> |                              |
    |                               |-- push encrypted blob ------>|
    |                               |                   decrypt -> "hello"
    |                               |<-- delete message -----------|
    |-- delete message ------------>|                              |
    |                               |                              |
    |-- PANIC --------------------->|                              |
    |                               |------- PANIC signal -------->|
    |   [show fake page]            |   [delete all]   [show fake page]
```

---

## Room Lifecycle

1. **Created** → first person enters (via any tab)
2. **Active** → two people connected, messages flowing
3. **Dissolving** → one person leaves, other sees "you're alone"
4. **Dead** → last person leaves, `onDisconnect` wipes entire room from Firebase

Nothing survives.

---

## Threat Model

| Threat | Protected? | How |
|--------|-----------|-----|
| Firebase reading messages | Yes | AES-256-GCM, server only sees ciphertext |
| Someone guessing room path | Yes | Path is derived via PBKDF2 — cannot be reversed to the word |
| Browser history leaking room | Yes | Uses #fragment (never sent to server) |
| Messages persisting | Yes | Self-delete after 3s delivery + room dissolves |
| Physical shoulder-surfing | Yes | Panic button + Esc = instant fake error page |
| Network traffic analysis | No | Firebase sees IPs, timing, connection patterns |
| Brute-forcing short words | Partially | PBKDF2 slows it down but 3-char words are still weak |
| Malicious host swapping JS | No | Whoever deploys controls the code users receive |
| RAM/forensics on device | No | Messages live in DOM until tab closes |

---

## Version History

- v1: PeerJS WebRTC (didn't work across networks)
- v2: WebRTC + Firebase signaling (ICE issues)
- v3: Firebase-only messaging (works everywhere)
- v4: Security fixes (hashed paths, fragment URLs, clock skew, 2-cap)
- v5: Design system (Soft Card Minimal)
- v6: Final polish (emoji picker, activity popover, alone detection, smooth transitions)

---

## Future Ideas (not implemented)

- Typing indicator
- "Someone was looking for you" (breadcrumb when partner was in room and you weren't)
- Multiple panic page presets (selectable by host)
- QR code on create screen
- Room auto-destruct timer (30/60 min)
- Voice messages
- Image sharing
- PWA (installable on homescreen)
- Group chat (3+ people)

---

## Legal Position

- Open source under MIT license
- No user data collected or stored
- Firebase sees only encrypted blobs + connection metadata
- Cannot comply with decryption orders (don't have keys)
- Disclaimer in legal.html covers liability
- Framed as privacy/educational tool, not anti-law-enforcement

---

## Credits

Built by Rahul Giri. 2026.
