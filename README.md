# Multithreaded Web Server in Rust

A multithreaded HTTP web server built from scratch in Rust using only the standard library (`std`).

This project is a guided implementation of the final project (Chapter 21) from **[The Rust Programming Language](https://doc.rust-lang.org/book/)** book.

## Features & Concepts Applied

- **TCP & HTTP Parsing:** Listens for incoming TCP connections on `127.0.0.1:7878` and parses raw HTTP requests to serve static HTML pages (`/` and `/sleep`, plus a `404` fallback).
- **Custom Thread Pool:** Replaces single-threaded execution with a fixed-size pool of worker threads to handle concurrent requests without spawning unbounded threads.
- **Concurrency Primitives:** Uses channels (`std::sync::mpsc`) combined with `Arc<Mutex<T>>` to safely share the job receiver across multiple worker threads.
- **Graceful Shutdown:** Implements the `Drop` trait on `ThreadPool` to close the channel and wait (`join`) for active workers to finish their current jobs before shutting down.

## Project Structure

```text
├── src/
│   ├── lib.rs       # ThreadPool, Worker, and Job implementations
│   └── main.rs      # TCP listener, HTTP routing, and response handling
├── hello.html       # Response page for valid routes
├── 404.html         # Response page for unknown routes
└── Cargo.toml
```

## How to Run

1. Make sure you have [Rust and Cargo](https://rust-lang.org/tools/install) installed.
2. Clone the repository and run the server:
   ```bash
   git clone https://github.com/jonas1541/multithreaded-web-server-rust.git
   cd multithreaded-web-server-rust
   cargo run
   ```
3. Open your browser and visit `http://127.0.0.1:7878` (or `http://127.0.0.1:7878/sleep` to test concurrent request handling).

> **Note:** As designed in the book to demonstrate graceful shutdown without external crates, the server is configured with `.take(2)` and will automatically shut down after handling two requests.

## Acknowledgments

* Original architecture and code design by **Steve Klabnik, Carol Nichols, and the Rust Community** in *The Rust Programming Language*.
