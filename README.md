## Arda Zeybek

Full-stack developer at **Tech Talent Space**, working on [Qalentis](https://www.qalentis.com), an AI-powered hiring and HR performance platform.
I build backend systems and developer tools, each shipped with tests and CI.

<p>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring_Boot" />
<img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka" />
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
<img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>

[CV (English)](https://raw.githubusercontent.com/ardazeybek-dev/cv/main/Seyid-Arda-Zeybek-CV-EN.pdf) · [CV (Türkçe)](https://raw.githubusercontent.com/ardazeybek-dev/cv/main/Seyid-Arda-Zeybek-CV-TR.pdf)

---

### Selected work

| Project | Description |
| --- | --- |
| [spring-kafka-orders](https://github.com/ardazeybek-dev/spring-kafka-orders) | Two Spring Boot services that communicate only through Kafka: ordering by key, retries, dead letter topic, idempotent consumers |
| [microservice-management-panel](https://github.com/ardazeybek-dev/microservice-management-panel) | Full-stack panel with dynamic RBAC, RabbitMQ RPC and pgvector RAG with a retrieval benchmark, covered by 120+ integration tests and a Kubernetes smoke test in CI |
| [raft-lab](https://github.com/ardazeybek-dev/raft-lab) | Raft consensus in Go, tested with 500 deterministic fault-injection runs |
| [cihaz-servis-merkezi](https://github.com/ardazeybek-dev/cihaz-servis-merkezi) | Device service center on ASP.NET Core and SQL Server: warranty lookup, service tickets, QR-verified certificates |
| [chunkmap](https://github.com/ardazeybek-dev/chunkmap) | Finds duplicated data across and inside files with FastCDC and BLAKE3, written in Zig |
| [simit-martisi](https://github.com/ardazeybek-dev/simit-martisi) | 3D mobile game, published on the App Store and Google Play |

### Türkiye toolkit

Small, tested libraries for Turkish data that general-purpose tools handle incorrectly.

| Package | Description |
| --- | --- |
| [trkit](https://github.com/ardazeybek-dev/trkit) | Turkish casing, sorting, slugify, TCKN, IBAN and plate validation (Python, [JS](https://github.com/ardazeybek-dev/trkit-js)) |
| [kvkk](https://github.com/ardazeybek-dev/kvkk) | Finds and masks Turkish personal data in files, logs and dumps |
| [efatura](https://github.com/ardazeybek-dev/efatura) | Parses e-Fatura / e-Arşiv (UBL-TR) XML and validates the totals |
| [ekstre](https://github.com/ardazeybek-dev/ekstre) | Converts bank statement exports into clean, typed transactions |
| [bordro](https://github.com/ardazeybek-dev/bordro) | Payroll calculation, gross to net and net to gross (TypeScript) |

### Open source

[240+ merged pull requests](https://github.com/search?q=author%3Aardazeybek-dev+is%3Apr+is%3Amerged+-user%3Aardazeybek-dev&type=pullrequests) in 130+ projects, mostly bug fixes with tests. Some of them:

- [Symfony](https://github.com/symfony/symfony): fixed deadlock handling in the Lock component's database stores, so competing processes retry instead of failing ([#70036](https://github.com/symfony/symfony/pull/70036)), and Ctrl+C handling on Windows ([#70146](https://github.com/symfony/symfony/pull/70146)), both merged
- [deck.gl](https://github.com/visgl/deck.gl): fixed layers with transitions crashing on WebGPU ([#11839](https://github.com/visgl/deck.gl/pull/11839), merged)
- [autoprefixer](https://github.com/postcss/autoprefixer): fixed invalid `-webkit-gradient()` output for color stops without a position ([#1619](https://github.com/postcss/autoprefixer/pull/1619), merged)
- [Hutool](https://github.com/chinabugotech/hutool) (Java): five merged fixes, including silently wrong amounts above the `int` range ([#4475](https://github.com/chinabugotech/hutool/pull/4475)) and cron schedules that skipped the rest of the day ([#4483](https://github.com/chinabugotech/hutool/pull/4483))
- Go libraries: [goja](https://github.com/dop251/goja/pull/940), [ojg](https://github.com/ohler55/ojg/pull/381), [cascadia](https://github.com/andybalholm/cascadia/pull/107) and [gomarkdown](https://github.com/gomarkdown/markdown/pull/432), merged
- Also merged: [Monica](https://github.com/monicahq/monica/pull/8449) (PHP), [Humanizer](https://github.com/Humanizr/Humanizer/pull/2098) (C#), [Pygments](https://github.com/pygments/pygments/pull/3705) (Python), [docx](https://github.com/dolanmiu/docx/pull/4056) (TypeScript), [pdf-rs](https://github.com/pdf-rs/pdf/pull/324) (Rust), [JSqlParser](https://github.com/JSQLParser/JSqlParser/pull/3051) (Java) and [http4k](https://github.com/http4k/http4k/pull/1661) (Kotlin)

### Certifications

- **Cisco**: Ethical Hacker
- **Anthropic**: Model Context Protocol, Advanced Topics
- **Hugging Face**: AI Agents Fundamentals
- **Databricks**: Generative AI Fundamentals
- **Kaggle**: Advanced SQL

[More on LinkedIn](https://www.linkedin.com/in/seyid-arda-zeybek/details/certifications/)
