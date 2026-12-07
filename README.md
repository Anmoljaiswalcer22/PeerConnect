# URL Shortener

A lightweight, dependency-free URL shortening service built with **C++17** and **raw POSIX sockets**, featuring an HTTP/1.1 server implemented from scratch without external networking libraries or web frameworks.

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![HTTP](https://img.shields.io/badge/HTTP-1.1-blue)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS-lightgrey)
![Dependencies](https://img.shields.io/badge/External%20Dependencies-None-brightgreen)

## Overview

This project converts long URLs into compact short links and redirects visitors to the original destination. It demonstrates low-level network programming, concurrent request handling, thread safety, and efficient URL mapping.

## Features

| Feature | Description |
| --- | --- |
| Custom HTTP server | HTTP/1.1 implemented directly on POSIX sockets |
| Concurrency | Thread-per-connection architecture for handling multiple clients |
| Thread safety | Shared URL mappings are protected during concurrent access |
| Consistent mapping | The same original URL maps to the same short code |
| Short codes | Random 7-character Base62 codes (`A-Z`, `a-z`, `0-9`) |
| Custom aliases | User-defined short codes for personalized links |
| Redirection | Short links resolve to their original destinations |
| Portability | Designed for Linux and macOS |

## Tech Stack

| Technology | Purpose |
| --- | --- |
| C++17 | Core application logic |
| POSIX sockets | TCP networking and client connections |
| HTTP/1.1 | Client-server communication |
| C++ multithreading | Concurrent connection handling |
| Thread synchronization | Safe access to shared URL mappings |
| Base62 | Compact, URL-friendly short codes |

## Architecture

```mermaid
flowchart TD
    A[Client / Browser] --> B[POSIX TCP Socket Server]
    B --> C[Thread per Connection]
    C --> D[HTTP Request Handling]
    D --> E[URL Shortening]
    D --> F[URL Resolution]
    E --> G[Base62 Code / Custom Alias]
    G --> H[Thread-Safe Link Store]
    F --> H
    H --> I[HTTP Response / Redirect]
    I --> A
```

## Example

The host, port, and generated code below are illustrative.

| Type | URL |
| --- | --- |
| Original URL | `https://example.com/articles/network-programming` |
| Generated short URL | `http://localhost:8080/aB3xY7z` |
| Custom alias | `http://localhost:8080/networking` |

## Key Engineering Concepts

- Low-level TCP/IP socket programming
- HTTP request and response handling
- Multithreaded server architecture
- Thread synchronization and shared-state management
- Unique short-code generation and URL lookup
- Server-side URL redirection

## Future Enhancements

- Persistent storage for URL mappings
- Click analytics and usage statistics
- URL expiration and link management
- Rate limiting and abuse prevention
- Thread pool for improved scalability
- Docker support and automated testing
