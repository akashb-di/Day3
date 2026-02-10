# Building an IVR with Plivo, Flask & Redis

## A Complete Beginner's Guide to the Architecture and Concepts

---

## 1. Why Flask Instead of Plain Python Scripts?

A plain Python script runs top-to-bottom and exits. That's a problem when Plivo needs to *reach your code* over the network in real time.

When someone calls your Plivo number, Plivo's servers send an HTTP POST request to a URL you've configured — a **webhook**. Your code needs to be sitting at that URL, listening and ready to respond. A regular script has no way to do this. It has already finished running.

**Flask** is a lightweight Python web framework that solves this. It runs a persistent web server that:

- Binds to a port (usually 5000)
- Defines URL **routes** (e.g., `/answer-call`, `/handle-input`)
- Waits indefinitely for incoming HTTP requests
- Executes your handler function when a request arrives
- Returns a response (in our case, Plivo XML)

### Core Flask Concepts

**Routes** are URLs your server responds to. Each route maps to a Python function:

```python
@app.route('/answer-call', methods=['POST'])
def answer_call():
    # Process the incoming call
    # Return XML instructions
```

**GET vs POST**: GET retrieves data, POST sends data. Plivo webhooks use POST because Plivo is *sending* call details (caller number, call ID, digits pressed, etc.) to your server.

**Request/Response cycle**: Plivo sends a request containing call info → your Flask route processes it → your function returns XML → Plivo reads that XML and acts on it.

**Starting Flask**: Run `flask run` or `python app.py` in your terminal. The server starts and listens on port 5000 until you stop it.

### The Bottom Line

Without a web server, there is no "door" for Plivo to knock on. Flask provides that door.

---

## 2. ngrok — Exposing Your Local Server to the Internet

### The Problem

Your Flask server runs on `localhost:5000`. That address only exists on your computer. Plivo's servers are out on the public internet — they cannot reach `localhost`.

### ngrok's Role

ngrok creates a secure tunnel from a public URL to your local machine:

```
https://abc123.ngrok.io  →  localhost:5000
```

Now when you configure Plivo to send webhooks to `https://abc123.ngrok.io/answer-call`, the request travels through ngrok's tunnel and arrives at your Flask server as if Plivo were on your local network.

### The Complete Call Flow

```
Caller dials        Plivo Cloud          ngrok Tunnel         Your Machine
your number         (internet)           (internet)           (localhost:5000)

  📱                  ☁️                   🔗                   💻
  │                   │                    │                    │
  │── incoming call ─→│                    │                    │
  │                   │── POST to ────────→│                    │
  │                   │  abc123.ngrok.io   │── forwards to ───→│
  │                   │  /answer-call      │   localhost:5000   │
  │                   │                    │   /answer-call     │
  │                   │                    │                    │
  │                   │                    │   Flask route runs,│
  │                   │                    │   builds XML       │
  │                   │                    │                    │
  │                   │                    │←── XML response ──│
  │                   │←── XML response ──│                    │
  │←── Plivo reads ──│                    │                    │
  │   XML & plays     │                    │                    │
  │   audio/gathers   │                    │                    │
  │   input etc.      │                    │                    │
```

ngrok is just a passthrough — it doesn't process anything. It simply makes your local machine addressable from the public internet.

### Why Not Just Deploy?

During development, you want fast iteration. Change code, save, and test immediately with no deployment wait. ngrok is a **development-only** tool. In production, you replace the ngrok URL with a real server address (e.g., `https://myapp.herokuapp.com/answer-call`) and the rest of the flow stays identical.

---

## 3. The Data Layer — Redis, PostgreSQL, and SQLAlchemy

Your IVR needs two kinds of data storage: fast ephemeral storage for active calls, and durable permanent storage for records and configuration.

### Redis — Fast, Ephemeral Storage

Redis is an **in-memory data store**. Data lives in RAM, making reads and writes extremely fast (sub-millisecond).

**Key characteristics:**

- Data can expire automatically using TTL (time to live)
- Perfect for data that is temporary by nature
- Accessed via simple key-value operations

**In our IVR, Redis stores:**

- Active call state (which menu the caller is on right now)
- Caller navigation tracking (what buttons they've pressed so far)
- Session data that only matters while the call is in progress

**Example:** When caller 555-1234 presses "1" for sales, you store `call:abc123 → {menu: "sales", level: 2}` in Redis with a 30-minute TTL. Once the call ends, the data expires on its own.

**Verification:** Run `redis-cli ping` in your terminal. If Redis is running, it returns `PONG`. If you get a connection refused error, start it with `brew services start redis`.

### PostgreSQL — Durable, Structured Storage

PostgreSQL is a **relational database**. Data persists to disk and survives server restarts.

**Key characteristics:**

- Data is organized in tables with defined schemas
- Supports complex queries, joins, and indexing
- ACID-compliant (reliable transactions)

**In our IVR, PostgreSQL stores:**

- Call logs (who called, when, duration, outcome)
- Caller history (how many times has this number called before?)
- Menu configurations (what options exist, what audio to play)
- Any data you need to query, report on, or keep permanently

**Verification:** Open TablePlus, create a new connection with host `localhost`, your Mac username as the user, leave the password blank, and hit "Test." A green indicator means PostgreSQL is accessible.

### SQLAlchemy — The Python-to-Database Bridge

SQLAlchemy is a Python library that lets you interact with PostgreSQL using Python objects instead of raw SQL.

Instead of writing:

```sql
SELECT * FROM call_logs WHERE caller = '555-1234';
```

You write:

```python
CallLog.query.filter_by(caller='555-1234').all()
```

SQLAlchemy handles connection pooling, SQL escaping, schema management, and maps database rows to Python objects. Your entire codebase stays in one language.

### How They Work Together

Think of Redis as your **working memory** and PostgreSQL as your **long-term memory**:

1. Call comes in → store active state in **Redis** (fast access during the call)
2. Caller navigates menus → update state in **Redis** on each webhook
3. Call ends → write a permanent log to **PostgreSQL**
4. Later → query **PostgreSQL** for reports, analytics, and caller history

---

## 4. How Plivo Voice Works

### The Webhook Loop

Plivo voice applications work through a repeating request-response cycle:

1. Someone calls your Plivo number
2. Plivo sends a **webhook** (POST request) to your server with call details
3. Your server responds with **XML instructions** (what to say, what to do)
4. Plivo executes those instructions
5. If an instruction triggers another webhook (like `<GetDigits>`), the cycle repeats

### Key XML Elements

**`<Speak>`** — Text-to-speech. Plivo reads text aloud to the caller.

```xml
<Speak>Welcome to Acme Support.</Speak>
```

**`<Play>`** — Plays a pre-recorded audio file.

```xml
<Play>https://example.com/welcome.mp3</Play>
```

**`<GetDigits>`** — Waits for the caller to press buttons on their keypad, then sends those digits to another webhook URL.

```xml
<GetDigits action="https://abc123.ngrok.io/handle-input" method="POST" timeout="10" numDigits="1">
    <Speak>Press 1 for sales, 2 for billing.</Speak>
</GetDigits>
```

**`<Redirect>`** — Sends the call to a different URL for the next set of instructions.

```xml
<Redirect>https://abc123.ngrok.io/next-menu</Redirect>
```

### A Complete Example

```xml
<Response>
    <Speak>Welcome to Acme Support. Press 1 for sales, 2 for billing.</Speak>
    <GetDigits action="https://abc123.ngrok.io/handle-input"
               method="POST" timeout="10" numDigits="1">
        <Speak>Please make your selection now.</Speak>
    </GetDigits>
    <Speak>We didn't receive any input. Goodbye.</Speak>
</Response>
```

**What happens:**

1. The first `<Speak>` reads the menu options aloud.
2. `<GetDigits>` pauses and listens. The inner `<Speak>` plays while waiting.
3. If the caller presses "1", Plivo POSTs `Digits=1` to `/handle-input`. Your Flask route reads the value, decides what to do, and returns new XML.
4. If the caller presses nothing within the timeout, execution falls through to the final `<Speak>` and the call ends.

### The Key Mental Model

Plivo XML is **not** a program that runs all at once. It is a sequence of instructions that Plivo executes top-to-bottom. Every time a `<GetDigits>` or `<Redirect>` fires, it hits your server again for the **next** set of instructions.

Your IVR is really a series of request-response cycles. Each webhook is Plivo asking *"what should I do next?"* and your Flask route answers with fresh XML.

---

## 5. Putting It All Together

Here is the complete architecture of your IVR system:

```
                    ┌──────────────────────────────────┐
                    │          Your Machine             │
   Phone Call       │                                   │
       │            │   Flask Server (localhost:5000)    │
       ▼            │      │              │             │
   Plivo Cloud ───→ ngrok ──→  /answer-call             │
       ▲            │      │  /handle-input             │
       │            │      │  /end-call                 │
   XML Response ←───│──────┘                            │
                    │         │              │          │
                    │     Redis           PostgreSQL    │
                    │  (active state)   (permanent logs)│
                    └──────────────────────────────────┘
```

**The development stack:**

| Component    | Role                          | Runs On        |
|-------------|-------------------------------|----------------|
| Flask       | Web server, handles webhooks  | localhost:5000 |
| ngrok       | Public URL tunnel             | localhost:4040 |
| Redis       | Active call state storage     | localhost:6379 |
| PostgreSQL  | Permanent data storage        | localhost:5432 |
| SQLAlchemy  | Python ↔ PostgreSQL bridge    | (Python library)|
| Plivo       | Telephony provider            | Cloud          |

**The runtime flow for every call:**

1. Caller dials your Plivo number
2. Plivo POSTs call details to your ngrok URL
3. ngrok forwards to your Flask server on localhost
4. Flask route runs, stores call state in Redis, returns XML
5. Plivo executes the XML (speaks, gathers input, etc.)
6. Caller presses a button → Plivo POSTs digits to your next webhook
7. Flask reads digits, updates Redis state, returns new XML
8. Repeat steps 5–7 for each menu level
9. Call ends → Flask writes a permanent log to PostgreSQL via SQLAlchemy
10. Redis state expires automatically via TTL
