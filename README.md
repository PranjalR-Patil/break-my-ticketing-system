# Break-My-Ticketing-System

An interactive flash-sale concurrency lab demonstrating race conditions across 100 seats and up to 1,000 simulated concurrent buyers.

## Project Goal
- **Unsafe Mode (`NONE`):** Intentionally trigger overselling under concurrent load.
- **Pessimistic Locking (`DB_LOCK`):** Prevent double-booking using PostgreSQL `SELECT ... FOR UPDATE`.
- **Atomic Update (`ATOMIC`):** Use conditional atomic SQL updates to handle bursts safely.

## Planned Tech Stack
- **Frontend:** React + TypeScript + Vite + Tailwind CSS
- **Backend:** *(Node.js/TypeScript OR Python/FastAPI — pick one!)*
- **Database:** PostgreSQL

## Status
🚧 Currently in Day 0 setup (initializing repo and database connection).