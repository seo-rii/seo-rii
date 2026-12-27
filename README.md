# Hi, I'm Seohyun Lee (`seorii`) 👋

I'm a computer science undergraduate at [KAIST](https://www.kaist.ac.kr/en/). I build online judges, in-browser compilers, and AI-powered learning tools. I'm currently serving in the **AI Systems Development Unit of the Republic of Korea Air Force**.

[Website](https://seorii.page) · [Blog](https://log.seorii.page) · [LinkedIn](https://www.linkedin.com/in/seorii) · [Email](mailto:me@seorii.page)

## 🛠️ Open source

- **[edwardkim/rhwp](https://github.com/edwardkim/rhwp)** · Contributor — I led development of the Skia renderer for this HWP/HWPX viewer and editor built with Rust and WebAssembly. I also built the Windows editor host in WinUI 3 and integrated native rendering and editing into Flutter.
- **[aonohako](https://github.com/seo-rii/aonohako)** — A Go service that compiles and runs online judge submissions and streams results using server-sent events (SSE). It supports 100+ languages and toolchains on Cloud Run and self-hosted runners.
- **[durante](https://github.com/seo-rii/durante)** — An experimental tool for measuring how much work a program and its child processes perform on Linux x86-64. It pairs a DynamoRIO client written in C with a Rust supervisor to count instructions and enforce work budgets.
- **[wasm-idle](https://github.com/seo-rii/wasm-idle)** — A WebAssembly platform for compiling and running code entirely in the browser. It supports Emscripten-built GCC, Clang/LLVM targeting WASI, and Pyodide.
- **[nunui](https://github.com/seo-rii/nunui)** — A Material 3 component library for Svelte, used in Jungol and TTL.
- **[electron-acrylic-window](https://github.com/seo-rii/electron-acrylic-window)** · Archived — Adds acrylic backgrounds to Electron windows on Windows 10 and 11.

<details>
<summary>More on rendering, sandboxing, and compiler runtimes</summary>

### rhwp

- Built CanvasKit and native Skia backends with layered surfaces, tile caching, parallel rasterization, and GPU rasterization.
- Added character and paragraph formatting and support for image objects to the Windows editor. Integrated the desktop and mobile runtime bundles and native bridges for Flutter.

### aonohako

- Supports batch judging, special judges (SPJs), interactive problems, and Entry block programs. `communication-v1` connects 2–64 participant programs. `Pipeline V1` runs multiple stages as one atomic operation.
- Runs submissions and interactors under separate user IDs. The sandbox uses `seccomp` and `setrlimit`, protects submission files in `box/` from changes, and limits `tmpfs` usage. Self-hosted runners apply per-run cgroup v2 limits and can use durante to restrict AVX and SIMD instructions.
- Generates grouped production images and separate images for each language's CI smoke tests from one catalog, `runtime-images.yml`. It pins checksums and supports SBOM and provenance checks. The catalog includes C/C++, Rust, Go, Java 25, Python with machine learning libraries, PyPy, proof and verification tools (Lean, Coq/Rocq, Isabelle, Agda, Dafny), and HDL simulators.

### durante

- Tracks `fork`, `vfork`, `posix_spawn`, and `exec` without double-counting inherited counters. Counts instructions at basic block entry and records the byte counts requested by `REP MOVS` and `REP STOS`, static latency bounds, and memory operand widths.
- Combines a patched DynamoRIO runtime with a Rust supervisor to virtualize `CPUID` and `XGETBV` for `x86-64-v1` and `x86-64-v2`, restrict AVX and SIMD, enforce `--work-budget` during execution, and cap captured output.

### wasm-idle

- Isolates C, C++, and Python programs in Web Workers and caches runtime assets across sessions. The React, Vue, and Svelte adapters use `@wasm-idle/core`. The `@wasm-idle/node` package provides helpers for Node.js hosts.

</details>

## 💻 Featured projects

- **[Jungol](https://jungol.co.kr/)** — I rebuilt [HancomEducation](https://www.hancomac.com/)'s online judge. The Svelte frontend runs code in the browser with WebAssembly and offers LSP code completion. I wrote TypeScript microservices with Hono, a type-safe query library, and a [deployment tool](https://github.com/HancomAC/crunchy). I managed Google Cloud infrastructure, including GKE, with Terraform.
- **[codepass](https://codepass.co.kr/)** — The enterprise edition of Jungol. Samsung Electronics' DS division and its overseas branches, Samsung Display, SEMES, and STECO use it for algorithm training.
- **[TTL](https://github.com/seo-rii/ttl)** — A [timetable and graduation planner](https://ttl.seorii.page/) that pulls course data from KAIST's academic portal. During registration week, it reached about 2,000 weekly active users and peaked at 1,400 users in a 30-minute window.
- **[Ringle AI Tutor](https://www.ringleplus.com/en)** — I built real-time audio streaming with React, React Native, and Ruby on Rails. I sped up the Python evaluation pipeline by about 5× to enable live speech assessment on Kubernetes.
- **PLAT** — At [The Dimension Company](https://dimension.company/), I built a Three.js community platform with a custom 3D layout library, WebRTC calls, horizontally scalable WebSocket messaging, and Svelte plugins.
- **[kaporido](https://github.com/seo-rii/kaporido_v2)** — A GUI and a [C++-backed Python SDK](https://github.com/seo-rii/loq2) for Puoribor, the AI competition game at the 2023 KAIST–POSTECH Science War.

## 📍 Experience

### Work and research

- **ROK Air Force · AI Systems Development Unit** (지능정보체계관리단 AI체계개발대) — Software and AI Engineer · Apr 2025 – Jan 2027
- **[CASYS Lab](https://casyslab.kaist.ac.kr/) at [KAIST](https://www.kaist.ac.kr/en/)** — Research Intern, multi-tier memory systems · Dec 2024 – Feb 2025
- **[HancomEducation](https://www.hancomac.com/)** — Teaching Assistant and Developer · Dec 2021 – Apr 2025
- **[Ringle](https://www.ringleplus.com/en)** — ML Developer Intern · Jul – Nov 2024
- **[The Dimension Company](https://dimension.company/)** (formerly HereWe, 여기우리) — Developer · Dec 2022 – Aug 2023

### Education and activities

- **[KAIST](https://www.kaist.ac.kr/en/)** — B.S. student, [School of Computing](https://cs.kaist.ac.kr/) · Mar 2022 – present
  - [VLAB](https://vlab.club/) · President · Sep 2023 – May 2024
  - [GDSC at KAIST](https://gdsc-kaist.github.io/) · Head of the Full-Stack Team · Sep 2023 – Feb 2024
- **[Incheon Academy of Science and Arts](https://iasa.icehs.kr/)** (IASA) · Mar 2019 – Feb 2021
  - NULL · Vice Chair · Mar 2019 – Feb 2020

## 🏆 Achievements

- **AI ROOKIE 2026** (MSIT / NIPA · 인공지능 루키 대회) — Top 10
- **2026 ROK Air Force Startup Competition** (공군창업경진대회) — Creativity Award (창의상)
- **2026 Cryptanalysis Competition** (암호분석경진대회) — Commander's Award, 777th Command (777사령관상)
- **NASA Space Apps Challenge 2025** — Global Finalist
- **KAIST–Upstage LLM Project Hackathon** — 1st place
- **[ICPC](https://icpc.global) Seoul Regional** — 64th in 2024 and 40th in 2022
- **[KOI](https://koi.or.kr) 2021 Final Round** — Silver medal

<details>
<summary>More competitive programming and hackathon results</summary>

- ICPC 2024 Seoul Regional — 45th in qualifying
- [UCPC](https://ucpc.me) 2024 — 44th in the final, 45th in qualifying
- UCPC 2023 — 38th in the final, 40th in qualifying
- ICPC 2022 Seoul Regional — 16th in qualifying
- UCPC 2022 — 39th in the final, 38th in qualifying
- KOI 2021 — Silver in qualifying
- Incheon Student SW Hackathon 2020 — 1st place
- KOI 2019 — Bronze in the final, silver in qualifying
- KOI 2018 — Silver in both the final and qualifying
- KCF 2018 — 2nd place in the final

[My solved.ac profile](https://solved.ac/seorii)

</details>
