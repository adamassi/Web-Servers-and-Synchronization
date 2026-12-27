# Multi-threaded Web Server in C

A concurrent HTTP server built from a single-threaded base server. It adds a fixed **POSIX thread pool**, a bounded request queue synchronized with **mutexes and condition variables**, configurable **overload policies**, and **per-request and per-thread statistics** reported in the HTTP response headers.

Course assignment (HW3, "Web Servers and Synchronization"), Operating Systems, Technion.

## Architecture

```mermaid
flowchart LR
    C["Clients"] -->|TCP connections| M["Main thread<br/>accept() + timestamp"]
    M -->|enqueue<br/>apply overload policy when full| Q[("Bounded queue<br/>mutex + 2 condition variables")]
    Q -->|dequeue| W1["Worker 1"]
    Q -->|dequeue| W2["Worker 2"]
    Q -->|dequeue| WN["Worker N"]
    W1 & W2 & WN --> H["Request handler<br/>static files · CGI"]
    H -->|response + Stat-* headers| C
```

- **Producer/consumer without busy waiting:** the main thread is the producer and the workers are consumers. Workers sleep on one condition variable while the queue is empty, and the main thread sleeps on another while the queue is full, depending on the policy. A single mutex protects the queue and the in-flight request count.
- **Capacity accounting:** "full" counts both waiting requests and requests that workers are currently handling, so the configured limit bounds the total load on the server.

## Overload policies

Selected with the last command-line argument and applied when a new connection arrives at a full server:

| Policy | Behavior |
| --- | --- |
| `block` | The main thread waits until a slot frees up |
| `dt` (drop tail) | The new connection is closed |
| `dh` (drop head) | The oldest waiting request is dropped and the new one is queued (if nothing is waiting, the new connection is dropped) |
| `bf` (block flush) | Waits until the server is completely idle, then drops the new connection |
| `random` | Drops a random half (rounded up) of the waiting requests, then queues the new one (if nothing is waiting, the new connection is dropped) |

**`.skip` requests:** when a worker handles a request whose path ends in `.skip`, it also removes the most recently queued request from the queue and serves it itself, bypassing the normal order.

## Statistics in response headers

| Header | Meaning |
| --- | --- |
| `Stat-Req-Arrival` | When the main thread accepted the connection (`gettimeofday`) |
| `Stat-Req-Dispatch` | Time the request waited in the queue before a worker picked it up |
| `Stat-Thread-Id` | The worker's index |
| `Stat-Thread-Count` | Total requests this worker has handled |
| `Stat-Thread-Static` / `Stat-Thread-Dynamic` | Static and dynamic requests this worker has handled |

## Building and running

```bash
make                                  # builds server, client and output.cgi; copies web files into ./public
./server <port> <threads> <queue_size> <block|dt|dh|bf|random>
```

Run the server from the repository root: it serves files from `./public`.

```bash
./server 8080 4 8 block

curl -i http://localhost:8080/home.html        # static content
curl -i "http://localhost:8080/output.cgi?1"   # dynamic content (CGI)
./client localhost 8080 /home.html             # bundled test client
```

Built and smoke-tested locally on macOS (the assignment targets Linux): static and CGI requests both return the `Stat-*` headers.

## Files

| File | Role |
| --- | --- |
| `server.c` | Argument parsing, thread pool creation, accept loop and overload policies |
| `Queue.c` / `Queue.h` | Linked-list request queue with arrival timestamps, removal from the head, the tail, or a random index |
| `shared.c` / `shared.h` | Shared state and per-thread arguments |
| `request.c` | Request parsing, static and dynamic handling, statistics headers, `.skip` handling |
| `segel.c`, `client.c`, `output.c` | Course-provided helpers: socket/IO wrappers, test client, sample CGI program |
