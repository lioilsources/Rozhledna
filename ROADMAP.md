# ROADMAP — Rozhledna

Hub obrazovek a oken všech počítačů na LAN (pracovní název): Rust agent a jádro (QUIC, VideoToolbox), Flutter hub.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: rozestavěné (Fáze 1 v kódu, čeká na dogfood)
- Poslední commit 2026-12-10
- Sdílené balíčky: žádné; chybí Ol1n Pass, telemetrie, žádost o hodnocení

## Zbývá

- [ ] Dogfood Fáze 0 (51 nezaškrtnutých kroků v `docs/dogfood/phase-0.md`; část odložena: glass-to-glass, srovnání s Moonlight a Screen Sharing) a Fáze 1 (týden ovládání Mac mini z MacBooku, `docs/dogfood/phase-1.md`)
- [ ] Fáze 2: dock, tiery, pixel budget, layout engine (grid, bsp, master_stack…), workspaces, zkratky (`Prompts/00-ROZHLEDNA_PLAN.md` §11, T2.1–T2.6)
- [ ] Fáze 3: okna jako zdroje, AX správa oken, clipboard (T3.1–T3.7)
- [ ] Fáze 4 Linux (GNOME Wayland, Mutter D-Bus, extension, RPM/deb), Fáze 5 Windows (DXGI/WGC, SendInput, MSI), Fáze 6 kvalita (HEVC/AV1, 120 Hz, audio), Fáze 7 rozšíření (§15)
- [ ] Otevřené otázky pro Olina: název, Windows stroj, open-source od prvního dne, GPU stroje s Leapem (O1, O3, O4, O6 v plánu kap. 3)
- [ ] Podpis a notarizace (`cargo xtask notarize`) a kontrola `docs/probes/macos-window-capture.md` S1–S10 (neověřeno)

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
