# Node Core Concepts

Small Node.js examples I wrote while learning how Node works under the hood. Each file covers one idea and is meant to be read and run on its own.

## What is inside

- **Streams:** readable, transform and pipeline examples, reading a large file line by line, redacting emails and gzipping the output (`streams*.js`, `node-streams.js`, `readable.js`, notes in `streams.md`)
- **Buffers and files:** `buffer.js`, `buffer-example.js`, `readFile.js`, `io.js`
- **Events:** a hand written event emitter and observer (`event-emitter.js`, `observer.js`)
- **HTTP and TCP:** a plain `http` server, caching with ETag and Last-Modified, a TCP server and client (`http.js`, `http-caching.js`, `core-modules.js`, `tcp-server.js`, `tcp-sender.js`)
- **Auth:** JWT and session login with Express (`jwt.js`, `session.js`, `handlers/`)
- **Worker threads:** splitting CPU work across threads (`worker_threads/`)
- **Design patterns:** adapter, builder, decorator, factory and proxy (`design-patterns/`, `builder-pattern.md`)
- **Basics:** callbacks, error handling, a linked list and a custom `map` (`callback.js`, `error-handling.js`, `linked-list.js`, `map.js`)

`node-grep` and `node-worker` are separate repos linked as git submodules.

## Run

You need Node.js.

```bash
npm install
node streams-pipeline.js
```

Swap in any file name to try a different example.
