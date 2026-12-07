![Lin Ju. Starred: RaGuard, where every model call runs on a local Ollama through a retrieve, analyze, fuzz, report pipeline; and Ferrite, an x86-64 OS from scratch whose own bootloader reaches long mode and a no_std Rust kernel that runs user programs in ring 3.](assets/hero.svg)

[![Portfolio — linnnn102.github.io](https://img.shields.io/badge/portfolio-linnnn102.github.io-34d399?style=flat-square&labelColor=0a0e16)](https://linnnn102.github.io/)
[![LinkedIn — linnnnj](https://img.shields.io/badge/linkedin-linnnnj-8b97a8?style=flat-square&labelColor=0a0e16&logo=linkedin&logoColor=8b97a8)](https://linkedin.com/in/linnnnj)

M.S. Computer Software Engineering at Northeastern University, in Boston. I build systems where the model is one component and the engineering around it does the rest: local LLM pipelines, agentic tool-calling, retrieval grounded in real taxonomies. Three years as a data engineer before grad school, then GPU software as a Software Developer Intern at NVIDIA. I co-authored *Ref-Adv: Exploring MLLM Visual Reasoning in Referring Expression Tasks*, accepted at ICLR 2026.

Full experience, research, and education → **[linnnn102.github.io](https://linnnn102.github.io/)**

---

[![★ RaGuard — a vulnerability copilot that never leaves your machine](assets/star-raguard.svg)](https://github.com/linnnn102/RaGuard)

`Python` · `Ollama / Qwen3` · `RAG` · `QLoRA / Unsloth` · `Docker` · `ffuf` · `SecLists`

Finds vulnerabilities in Python web apps, then proves them over HTTP. Every model call — orchestrator, specialists, and embedder — goes to a local Ollama, so there are no requests to model providers at runtime. It is also an experiment: how much of a generalist LLM's job can a fine-tuned 1.7B specialist take over, and what does that cost you?

```
source.py ─▶ retrieve CWE/CVE ─▶ Qwen3 static analysis
          ─▶ select SecLists wordlists ─▶ ffuf ─▶ report by CWE
```

- Retrieval grounds each finding in authoritative security taxonomy: 994 chunks of CWE definitions and real CVE examples, pulled by cosine similarity over `qwen3-embedding:0.6b` vectors. The knowledge base records which model embedded it and refuses to load a mismatched one.
- An LLM orchestrator runs a tool-calling loop and routes each narrow task to a specialist SLM — `analyze_code`, `select_wordlists`, `suggest_mitigations` — following NVIDIA's *[Small Language Models are the Future of Agentic AI](https://arxiv.org/abs/2506.02153)*, including the paper's S1–S6 LLM-to-SLM conversion loop.
- That loop is implemented end to end: 11.8K logged teacher-LLM calls curated down to an 820-example corpus, QLoRA fine-tuning on a free Colab T4, merged and quantized to GGUF for local serving. Scored on precision, recall, F1, latency, and token cost, the fine-tuned 1.7B **finishes a scan in about half the 8B's time while catching 95% of what it catches** (recall 0.600 vs 0.633), and swapping it in is one line of YAML.
- Every wordlist path is validated against the SecLists catalog before it reaches the generated `fuzz.sh`, so a path the model invented can never break a run. If the model is unreachable, a static CWE→wordlist map takes over.
- `docker compose up` runs the whole pipeline in two OWASP-hardened containers: vulnerable target, fuzzing runner, parsed report. Fuzz jobs are independent — one failure is reported instead of discarding the rest.

[![★ Ferrite — an x86-64 OS from scratch in Rust](assets/star-ferrite.svg)](https://github.com/linnnn102/Ferrite)

`Rust (no_std)` · `x86-64 Assembly / NASM` · `QEMU` · `GDB / LLDB` · `Make`

A small x86-64 operating system written from scratch: a two-stage NASM bootloader and a freestanding Rust kernel with preemptive multitasking, per-process address spaces, ring-3 user programs loaded from a persistent on-disk file system, and an interactive shell. No GRUB, no `bootloader` crate, no external Rust dependencies.

```
ferrite:/> run hello
Hello from a Rust program on disk! PID 3, line 1 of 3
ferrite:/> run evil
evil: write(kernel memory) returned 0xffffffffffffffff (refused)
evil: reading kernel memory at 0x10000...
[PID 4] killed: Page Fault at 0x8000000069
ferrite:/>
```

- **Boot.** Stage 1 loads stage 2 and the kernel with BIOS LBA reads in 32 KiB chunks. Stage 2 reads the E820 memory map, checks for long mode with CPUID, and goes from real mode to protected mode to long mode. A GDT with a TSS (separate double-fault stack) and an IDT cover all 32 CPU exceptions; the PIC is remapped, the PIT ticks at 100 Hz, and a PS/2 keyboard feeds a lock-free ring buffer.
- **Memory.** A bitmap frame allocator built from the E820 map, a kernel heap behind `alloc` (`Vec`, `String`, `BTreeMap`), and the kernel's own 4-level page tables. Unmapped guard pages turn null-pointer reads and stack overflows into clean faults.
- **Processes.** A timer-preempted round-robin scheduler with per-process kernel stacks; processes can sleep, yield and be killed. User processes get their own address space and run in ring 3, reaching the kernel only through `int 0x80`. The kernel checks every pointer a program passes it, and a program that faults is killed while the kernel keeps running.
- **Programs and storage.** User programs are separate Rust executables linked at `0x80_0000_0000` against a small system-call library. The build installs them onto a data disk, and the kernel's ELF loader runs them from `/bin`. An ATA PIO driver backs a hierarchical file system that is saved after every change, so files survive reboots.
- **Shell and tooling.** 25 commands for files, processes (`run PROGRAM &`, `ps`, `kill`), system info (`meminfo`, `memmap`, `diskinfo`) and fault injection (`crash null`, `crash stack`, `panic`). `make run` boots it in QEMU with serial on the terminal; `make debug` boots paused with a GDB stub. The build fails if the kernel outgrows the sectors the bootloader loads, rather than booting a truncated image.

---

## Also on the shelf

| Project | What it does | Built with |
|---|---|---|
| [IntelligentBistro](https://github.com/linnnn102/IntelligentBistro) | Restaurant ordering app you can talk to: Gemini function calling edits the cart, and every tool call is validated with Zod before it lands | TypeScript · Expo / React Native · Zustand · Node / Express · Gemini API |
| [JdAtlas](https://github.com/linnnn102/jd-atlas) | 3D map of the tech stack AI/ML job descriptions ask for, rebuilt daily from 57 public job boards. [Live map →](https://linnnn102.github.io/jd-atlas/) | Python · three.js / WebGL · NumPy · GitHub Actions |

## Toolbox

| Area | Stack |
|---|---|
| **Languages** | Python · TypeScript · Java · Rust · C · SQL |
| **AI systems** | Ollama · Qwen3 · Gemini API · RAG · LoRA · MCP |
| **Backend & data** | Node/Express · Spring Boot · Hibernate · PostgreSQL · BigQuery |
| **Infra** | Docker · Linux · Jenkins · GCP |

---

## 🐍 And, for fun

### [SnakeGame](https://github.com/linnnn102/SnakeGame) — C, SDL2, and a Makefile

```
┌──────────────────────────────┐
│  ●●●●●○                ◆     │    make check && make && ./snake
└──────────────────────────────┘
```

Classic snake in a real window. WASD or arrow keys to steer, space to start, ESC to quit. `make check` tells you which SDL2 libraries you're missing before you try to build.
