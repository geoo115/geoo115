### George Saad

Go backend & systems engineer based in London, UK. Focused on distributed services in Go, storage/filesystem internals, and security auditing.

#### Upstream & Security Contributions
- **Linux Kernel (`f2fs`)** — Authored `f2fs: fix use-after-free of sbi in f2fs_compress_write_end_io()`, resolving a concurrent unmount use-after-free in compressed writeback completion (merged mainline and backported across LTS trees).
- **Security Research ([CVE-2026-20706](https://nvd.nist.gov/vuln/detail/CVE-2026-20706))** — Identified a token-scope validation bypass on Gitea web archive download endpoints (`<= 1.26.1`).
- **Helm ([helm/helm#33077](https://github.com/helm/helm/pull/33077))** — Fix for non-keep resource-policy manifest handling in `action`.
- **Rclone ([rclone/rclone#10618](https://github.com/rclone/rclone/pull/10618))** — Chunk error preservation and rollback in `chunker` `copyOrMove`.
- **ik_llama.cpp ([ikawrakow/ik_llama.cpp#2631](https://github.com/ikawrakow/ik_llama.cpp/pull/2631))** — Fixed per-step checkpoint ring-slot state capture (merged).

#### Selected Projects
- **[Wholedropp](https://github.com/geoo115/Wholedropp)** — UK B2B wholesale marketplace built with Go (Chi), PostgreSQL, Redis, Next.js, and Stripe (split-supplier carts, BNPL credit workflows, UK VAT).
- **[E-commerceMicroservices](https://github.com/geoo115/E-commerceMicroservices)** — Seven Go microservices communicating over gRPC and asynchronous messaging behind a REST API gateway.
- **[charity-management-system](https://github.com/geoo115/charity-management-system)** — Full-stack charity operations platform in Go, PostgreSQL, and Next.js.
