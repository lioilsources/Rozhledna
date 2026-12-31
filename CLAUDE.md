# Rozhledna

## Účel
Hub obrazovek a oken všech počítačů na LAN (pracovní název): agent na stroji sdílí displeje a okna, hub je ukazuje jako dlaždice a posílá vstup. Rust (agent, jádro, QUIC přes `quinn`, VideoToolbox), UI hubu ve Flutteru. Zatím macOS ↔ macOS.

## Build a test
Rust z Homebrew rustup (`/opt/homebrew/opt/rustup/bin` do `PATH`):
```
cargo xtask lint                     # fmt, clippy, testy (gate)
cargo xtask gen-proto                # po změně proto/rozhledna.proto
cargo xtask bundle rz-agent          # dist/Rozhledna Agent.app
cargo xtask hub                      # dist/Rozhledna.app (Flutter hub)
cargo run -p rz-cli -- discover      # rzctl: discover | pair | sources | stats | trusted | forget
rz-agent --headless --source testpattern --bind 127.0.0.1:47493   # bez oprávnění a bez druhého stroje
```
Měření: `cargo run --release -p rz-codec --example vt-bench`, `tools/latency`.

## Mapa
- `proto/rozhledna.proto` protokol v1; `crates/rz-proto` typy, rámcování, hodiny.
- `crates/rz-net` QUIC, identita, mTLS, párování SAS, mDNS. `rz-capture` zdroje (`testpattern`, `macos_sck`). `rz-codec` kodeky. `rz-input` vstup.
- `crates/rz-agent` agent (menu bar), `rz-hub-core` jádro hubu, `rz-hub-ffi` C ABI pro Flutter, `rz-cli` (`rzctl`), `crates/xtask`.
- `hub/` Flutter hub (Swift plugin: textury, události, key grab). `spikes/` kód Fáze 0. `tools/latency`.
- `docs/probes/` průzkumy, `docs/dogfood/` checklisty fází, `DECISIONS.md`, `LATENCY.md`, `CHANGELOG.md`.

## Invarianty
- Hub nedekóduje víc pixelů, než zobrazuje (pixel budget); kurzor se kreslí lokálně na hubu, ne ve videu.
- Klávesy se posílají jako USB HID usage kódy (fyzická klávesa), ne znaky.
- Vlastní kód MIT OR Apache-2.0; kód z GPL/AGPL projektů se nekopíruje, FFmpeg jen dynamicky jako LGPL.
- Log agenta `--log-file` nesměrovat na externí svazek (macOS se ptá na přístup a agent visí).
- Rozhodnutí a naměřené hodnoty se zapisují do `DECISIONS.md` a `LATENCY.md`, ne jen do chatu.

## Kam dál
`Prompts/00-ROZHLEDNA_PLAN.md` (fáze, protokol, rizika), `README.md`, `docs/dogfood/phase-1.md`.
