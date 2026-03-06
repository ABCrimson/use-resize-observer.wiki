# @crimson_dev/use-resize-observer

> **v0.3.0** — [Changelog](https://github.com/ABCrimson/use-resize-observer/blob/main/CHANGELOG.md) · [Documentation](https://abcrimson.github.io/use-resize-observer/)

**Zero-dependency, Worker-native, ESNext-first React 19 ResizeObserver hook**

---

## Welcome

Welcome to the comprehensive wiki for `@crimson_dev/use-resize-observer` — a high-performance React hook library that provides element resize observation through a shared observer pool architecture.

This wiki serves as the complete reference for understanding, using, and contributing to the library.

## Quick Navigation

### 📚 Getting Started
- [[Installation]] — Install and configure the package
- [[Quick Start]] — Your first resize observer in 30 seconds
- [[Migration Guide]] — Migrating from `use-resize-observer@9` or other libraries

### 🏗️ Architecture
- [[Architecture Overview]] — How the shared pool, scheduler, and batching work
- [[Observer Pool]] — Deep dive into `ObserverPool` and the shared registry
- [[RAF Scheduler]] — `requestAnimationFrame` batching with `startTransition`
- [[Memory Management]] — `FinalizationRegistry`, `WeakMap`, and GC cleanup

### 📖 API Reference
- [[useResizeObserver]] — Primary React hook
- [[useResizeObserverEntries]] — Multi-element observation hook
- [[createResizeObserver]] — Framework-agnostic imperative factory
- [[createResizeObservable]] — EventTarget-based observable (`/core`)
- [[Server Entry]] — SSR/RSC safe mock (`/server`)
- [[Shim Entry]] — ResizeObserver polyfill (`/shim`)
- [[Types Reference]] — All exported TypeScript types

### 🧵 Worker Mode
- [[Worker Mode]] — Off-main-thread observation via `SharedArrayBuffer`
- [[SharedArrayBuffer Protocol]] — Binary layout, `Float16Array`, `Atomics`
- [[COOP COEP Headers]] — Required server headers for `crossOriginIsolated`

### ⚛️ Framework Integration
- [[Next.js Integration]] — App Router, Pages Router, SSR
- [[Remix Integration]] — React Router v7+
- [[Astro Integration]] — Island architecture
- [[Vite Integration]] — Development server configuration

### 🧪 Testing
- [[Testing Guide]] — Unit testing with mocks
- [[ResizeObserverContext]] — Dependency injection for tests
- [[Browser Testing]] — Vitest browser mode with Playwright

### ⚙️ Internals
- [[ES2026 Features]] — `using`, `Promise.try()`, `Error.isError()`, `Float16Array`
- [[TypeScript 6 Configuration]] — Strict mode, `isolatedDeclarations`
- [[Build System]] — tsdown, Rolldown, ESM-only output
- [[Bundle Size]] — Size-limit enforcement and tree-shaking
- [[CI CD Pipeline]] — GitHub Actions workflows

### 🤝 Contributing
- [[Contributing Guide]] — Development setup and PR process
- [[Code Style]] — Biome 2.4.5, conventions, patterns
- [[Release Process]] — Changesets, versioning, npm publishing

---

## At a Glance

| Property | Value |
|----------|-------|
| **Bundle size** | < 1.1 kB gzip (main entry) |
| **Dependencies** | 0 runtime |
| **React** | ≥ 19.3.0 |
| **TypeScript** | 6.0 strict |
| **Module format** | ESM only |
| **Node** | ≥ 25.0.0 |
| **License** | MIT |

## Entry Points

| Export Path | Description | Size |
|-------------|-------------|------|
| `@crimson_dev/use-resize-observer` | Primary hook + pool + scheduler | 1.03 kB |
| `@crimson_dev/use-resize-observer/worker` | SharedArrayBuffer worker mode | 1.31 kB |
| `@crimson_dev/use-resize-observer/core` | Framework-agnostic EventTarget | 362 B |
| `@crimson_dev/use-resize-observer/server` | SSR/RSC safe mock | 121 B |
| `@crimson_dev/use-resize-observer/shim` | ResizeObserver polyfill | 531 B |
