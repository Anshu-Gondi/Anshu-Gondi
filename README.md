<!-- Header -->
<div align="center">

# Anshu Gondi

**Systems & AI Infrastructure Engineer**  
Rust · C / C++ · Zig · Local-First Runtimes & Native Pipelines

`B.Tech (AI & ML) · India` · Open to internships & systems engineering work

[![Email](https://img.shields.io/badge/agondi982@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:agondi982@gmail.com)
[![YouTube](https://img.shields.io/badge/@ag__youtube-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@ag_youtube)

</div>

---

## // about

I build high-performance, local-first software and native runtime systems in **Rust**, **C**, **C++**, and **Zig**—eliminating cloud latency, recurring infrastructure bloat, and unnecessary runtime overhead.

My work spans full multi-crate backends, native C/C++/Zig FFI libraries, local inference/vision/OCR/DSP pipelines, and lightweight compiled interfaces (**Slint UI**).

---

## // how I build

| Principle | Practice |
|-----------|----------|
| **Local-first by default** | Run inference, OCR, and vector indexing locally without cloud API dependencies or runtime bloat. |
| **Deterministic boundaries** | Keep financial math, validation, and state transitions explicit in Rust/C++/Zig rather than letting models mutate raw data. |
| **Native FFI where earned** | Use Rust (`Axum`, `Candle`, `USearch`) with `C/C++` and `Zig` via C-ABI/FFI for hot paths, DSP, and integrity checks. |
| **Measured & verifiable** | Profile bottlenecks, test edge cases and invariants directly, and back claims with real numbers. |

---

## // core projects

### 💸 Kinetib
> **Local-first personal finance & financial literacy platform** · `Active Development`

Multi-crate Rust workspace (`Axum`, `Candle`, `USearch`) paired with a native `C++17`/Rust OCR engine and compiled **Slint UI** frontend, running local Qwen/embedding inference and document parsing in roughly **100–120 MB** idle RAM with full desktop and web backend support and zero cloud API requirements.

**Stack:** `Rust` `Axum` `Candle` `USearch` `C++17` `Slint UI`

---

### 🏫 CampusVision
> **Full-stack attendance & verification backend with native vision/scheduling** · `In Development`

Asynchronous Rust (`Axum`) API paired with a native `C++` FFI vision and scheduling core, `HNSW` indexing, and `ONNX Runtime` pipelines (`YuNet`, `ArcFace`, `Emotion-8-FerPlus`), verified at **1,000,000-record** scale (**14.96s** student upload processing, **18.86s** timetable conflict resolution).

**Stack:** `Rust` `Axum` `C++ (FFI)` `ONNX Runtime` `HNSW` `PostgreSQL` `Redis` `MinIO`

---

### 🎙️ Avoicia & 🔐 Zakanto
> **Offline voice/DSP runtime & native binary integrity module** · `Active Development`

* **Avoicia:** Zero-allocation `C23` DSP, vector quantization, and lock-free SPSC ring-buffer core paired with Rust worker threads and `sherpa-onnx` streaming ASR.
* **Zakanto:** Native `Zig` (`v0.2.0`) C-ABI licensing and binary integrity module built around `BLAKE3` keyed derivation and constant-time checks.

**Stack:** `C23` `Zig` `Rust` `BLAKE3` `sherpa-onnx` `Slint UI`

---

## // earlier builds & experiments

* **FinTally** — Earlier iteration of the local finance architecture (`React` / `FastAPI` + `Rust` / `C++` FFI), which evolved into **Kinetib**.
* **Revenue-AI** — Time-series forecasting and data analysis workspace (`Python`, `Django`, `PyTorch`, `XGBoost`, `TypeScript`).
* **TaskFlow-NgNode** — Task management and scheduling web app (`Angular`, `Node.js`, `Express`, `FastAPI`, `MongoDB`).

> *Legacy hardware note:* Early benchmarks on a dual-core Intel Celeron N4020 (8 GB RAM, CPU-only) predated my primary dev machine upgrade on July 17, 2026 (Intel Core i5-14450HX, 24 GB RAM, NVIDIA RTX 4050 6 GB VRAM).

---

## // stack

```text
Languages      Rust · C (C23) · C++ (C++17/23) · Zig · Python · TypeScript
Systems & FFI  C-ABI / FFI · SIMD · Lock-Free Ring Buffers · BLAKE3 · Slint UI
AI, Vision &   Candle · ONNX Runtime · llama.cpp · sherpa-onnx · USearch / HNSW · OpenCV
Backend & Data Axum · PostgreSQL · Redis · MinIO · Docker · Linux
```

<div align="center">
build local-first. verify invariants. ship cleanly.
</div>
