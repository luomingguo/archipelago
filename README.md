# Archipelago

A knowledge base of my study notes on computer systems and more, built from MIT open courses and open-source code. Plain Markdown, published as a searchable website.

**[Read online →](https://luomingguo.github.io/archipelago/)** · [中文说明](README.zh-CN.md)

> The notes are written mainly in Chinese. Code, course numbers and most technical terms are in English.

## Why "archipelago"

Each subject is an island. Internal links are the shipping routes between them. Every page should answer three questions: what is this about, what should I read first, and what can I read next?

## Where to start

| Area | Courses |
|---|---|
| Systems | [Database Systems (6.5830)](docs/zh/cs/computer_sys/65830_database_system) · [Distributed Systems (6.5840)](docs/zh/cs/computer_sys/65840_distributed_system) · [Operating Systems (6.1810)](docs/zh/cs/computer_sys/61810_os) · [Computer Systems Engineering (6.5810)](docs/zh/cs/computer_sys/65810_computer_sys_eng) |
| Software engineering | [Software Construction (6.1020)](docs/zh/cs/sw_eng/61020_element_of_software_construction) · [Software Design (6.1040)](docs/zh/cs/sw_eng/61040_software_design) · [Performance Engineering (6.1060)](docs/zh/cs/sw_eng/61060_software_performance_engineer) |
| Architecture and open source | [Computation Structures](docs/zh/cs/arch/computation_structures) · [Database internals](docs/zh/cs/opensource/db) |

Other subjects, including economics, management and psychology, are under [`docs/zh`](docs/zh).

## How it is built

```mermaid
flowchart LR
    md["Markdown in docs/"] --> lint["Notes linter"]
    lint --> astro["Astro + React site"]
    md --> rag["RAG indexer (optional)"]
    astro --> pages["GitHub Pages"]
    rag --> qa["Question answering with sources"]
```

- **One source of truth.** Text is never converted into JSX or database records, so it is not locked to any UI framework.
- **Checked before publishing.** CI lints the notes, then verifies routes, internal links and assets in the built site.
- **Readable without JavaScript.** Astro renders the content; React is used only for interactive parts such as search.

Stack: Astro, React, TypeScript, Tailwind CSS.

## Run locally

CI uses Node.js 24.

```bash
npm ci
npm ci --prefix frontend
npm run dev
```

Checks:

```bash
npm run notes:lint     # note structure and semantics, see NOTESTYLE.md
npm run site:check     # Astro and TypeScript
npm run site:build     # production build
npm run site:verify    # routes, links and assets (also needs: npm ci --prefix rag)
```

More: [frontend](frontend/README.md) · [RAG service](rag/README.md) · [deployment](deploy/README.md)

## Credits and licensing

This is an independent personal project. It is not affiliated with or endorsed by MIT. Course materials, images and quoted content remain under their original licences; check the source before reusing them.
