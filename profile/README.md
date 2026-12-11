# Love Wins Media — Open Source

Open-source libraries, audio & knowledge tools, and Active Record extensions built by **[Love Wins Media](https://lovewins.media)**, the makers of **[AudienceKit](https://audiencekit.com)** and **[Garage RAG](https://garagerag.app)**.

When a component stands on its own, we publish it under the **MIT License** so anyone can inspect, modify, and ship it in their own work.

- **Open-source directory & docs hub:** <https://lwm-luminx.github.io/>
- **AudienceKit open source:** <https://audiencekit.com/open-source/>
- **AudienceKit developer documentation:** <https://developer.audiencekit.com/>

---

## MIT-Licensed Open Source Projects

| Project | Stack | Documentation & Packages | What it does |
| :--- | :--- | :--- | :--- |
| **[`velvet-align`](https://github.com/lwm-luminx/velvet-align)** | Rust · ONNX Runtime · C FFI | [Docs](https://lwm-luminx.github.io/velvet-align/) · [crates.io](https://crates.io/crates/velvet-align) · [docs.rs](https://docs.rs/velvet-align) | Local syllable-by-syllable lyric forced alignment from audio you own (HTDemucs vocal stem separation + wav2vec2 CTC alignment + confidence scoring). |
| **[`diverse_shuffle`](https://github.com/lwm-luminx/diverse_shuffle)** | Ruby · Rust (`rb_sys`) | [Docs](https://lwm-luminx.github.io/diverse_shuffle/) · [RubyGems](https://rubygems.org/gems/diverse_shuffle) | Deterministic, seeded playlist & item shuffle under hard distance/attribute spacing rules with greedy, MMR, and DPP scoring (native Rust engine + identical pure-Ruby twin). |
| **[`retcon`](https://github.com/lwm-luminx/retcon)** | Ruby · Active Record · PostgreSQL | [Docs](https://lwm-luminx.github.io/retcon/) · [RubyGems](https://rubygems.org/gems/retcon) | VCS-style field-level version history for Active Record: attributed changesets, reviewable proposals, conflict detection, targeted actor reverts that keep later good edits, and field redaction. |
| **[`graph_query`](https://github.com/lwm-luminx/graph_query)** | Ruby · Active Record · PostgreSQL | [Docs](https://lwm-luminx.github.io/graph_query/) · [RubyGems](https://rubygems.org/gems/graph_query) | Graph traversals and Cypher queries (`MATCH`, `WHERE`, `RETURN`) over existing Active Record associations compiled to a single recursive CTE — zero PostgreSQL extensions required. |
| **[`garage-rag`](https://github.com/lwm-luminx/garage-rag)** | SwiftUI · Rust · PostgreSQL + `pgvector` · MCP 2.0 | [garagerag.app](https://garagerag.app/) · [Mac App Store](https://apps.apple.com/app/id6811306880) | Local-first personal Retrieval-Augmented Generation (RAG) pipeline, hybrid RRF full-text/vector knowledge index, and Model Context Protocol (MCP) 2.0 server. |

---

## Quick Install

```sh
# Rust CLI & crate — syllable-level lyric forced alignment
cargo install velvet-align

# Ruby gems — diverse shuffle, VCS-style Active Record history, and recursive-CTE graph walks
gem install diverse_shuffle retcon graph_query
```

---

## Source-Available AudienceKit SDKs

Our client and server SDKs for connecting to hosted AudienceKit instances (such as [`audiencekit-php`](https://github.com/lwm-luminx/audiencekit-php) and [`developer.audiencekit.com`](https://github.com/lwm-luminx/developer.audiencekit.com)) are published under the **AudienceKit SDK License** rather than an OSI open-source license; see [developer.audiencekit.com](https://developer.audiencekit.com/) for SDK guides and GraphQL/StaffQL API references.
