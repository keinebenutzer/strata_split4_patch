# strata_split4_patch — die All-Cards-Split-Engine für vier Karten, ohne Architektur-Hardcoding

**Bedienung: [LESEN.md](LESEN.md)** (check / einspielen / zurücknehmen / Ablauf vor `update.sh`). Details hier unten.

Der Patch, der aus Strata 0.1.59.1 die Split-Engine macht, die **jede Schicht auf allen Karten** laufen lässt
(2–4 Karten), plus die Skripte, die sie auf einem Rechner zum Laufen bringen, den niemand hier je gesehen hat.

**Basis:** `7726f80c` = Engine 0.1.59.1. **Ast mit dem Patch:** `agent/hermes-split4-arch` in `pott/strata_lokal`
(über `agent/hermes-multigpu`, Spitze `6fd5a3c5`).

## Worum es geht

Der Split war nie auf `sm_86` hartcodiert — er war nur **nicht freigeschaltet** und an einer Stelle **an eine
Zahl gebunden, die niemand aufgeschrieben hatte**. Beides ist jetzt anders:

| | vorher | jetzt |
|---|---|---|
| Build-Architektur | `STRATA_SPLIT_ARCH`, Default 86, nirgends erklärt | dieselbe Variable, aber die Karte wird gefragt (`install.sh`) und die Zahl kommt aus einer Tabelle |
| Was eine Karte kann | verteilt als `#if FNX_ARCH >= 80` über die Kernel | **`src/split/src/arch_caps.hpp`**: Shared Memory je Karte, dp4a, die beiden f16-mma-Familien, int8-Attention |
| Prompt-Kernel-Layout | 32 Spalten (CUDA) / 16 Spalten (HIP) — nach Backend entschieden | nach der **Shared-Memory-Grenze der Karte** entschieden; ein `static_assert` meldet eine unpassende Karte zur Build-Zeit statt nach drei Minuten Modell-Load |
| Kernel-Beweis auf einer fremden Karte | nur für AMD (Selftest war in CMake an HIP gebunden) | **auch für NVIDIA**: `strata-split-selftest` wird für CUDA gebaut, und die Engine läuft ihn vor dem Modell-Load auf jeder Architektur, die Strata nicht gefahren ist |
| Kartenanzahl 4 auf sm_86 | in der Regel-Tabelle nicht gelistet (auto sagte nein) | gelistet: gefahren und gemessen am 11.11.2026 (4× A4000, 106–116 tok/s) |
| Eine unbekannte Architektur | „only been run on sm_86/sm_120 cards" und Schluss | die Regel sagt in Worten, was die Karte hat: `arch_note` — „sm_75: 64 KiB shared memory a block, prompt kernel drops to 16 columns, 32 need 73 KiB, self-test proves the kernels first" |

## Die eine echte Architektur-Grenze (das war die Überraschung)

`k_gdn_ch_rec` (der Prompt-Pfad des rekurrenten Teils) braucht **72,6 KiB dynamisches Shared Memory** pro Block.
Die published Limits: 7.5 Turing **64 KiB**, 7.0 Volta 96 KiB, 8.6/8.9/12.x 99 KiB, 8.0 163 KiB, 9.0/10.x 227 KiB.

→ **vier Turing-Karten (2080, 3090, T4) können den 32-Spalten-Layout nicht starten.** Der Baum hatte die Lösung
schon, aber nur für AMD: 16 Spalten sind 56,6 KiB, bit-identische Ergebnisse. Diese Wahl hängt jetzt an der
Grenze der Karte, nicht am Backend. Fluchtweg ohne alles: `FNX_PF_GDN_CHUNK=0` (Reihe-für-Reihe-Kernel, 0 dynamisches Shared Memory).

Decode-Kernel sind unkritisch (18,0 KiB). `sm_98` gibt es nicht; reale Stufen sind 75, 80/86/87, 89, 90, 100/103/107/110, 120.

## Die Dateien

| Datei | was sie tut |
|---|---|
| `split4/strata_split4_all.patch` | der eine Großpatch (Basis `7726f80c`, 972 Zeilen, 15 Dateien; der gelegte Baum unterscheidet sich **null Zeilen** von der Ast-Spitze) |
| `split4/BASE.txt` | die Basis-Commit-Nummer, damit die Skripte sie nicht raten |
| `install.sh` | Karten fragen → prüfen → anwenden → bauen → beweisen. Optionen `--nur-pruefen`, `--ohne-bau`, `--zurueck`, `--selbsttest`, `--testbau`, `--arch`, `--karten` |
| `check_split4.py` | prüfen ohne zu ändern: Karten (nvidia-smi), Modell (GGUF), dieselbe Regel wie die Engine, plus der Bau-Befehl für diesen Rechner |
| `aufraeumen.sh` | melden, was der Patch tut; Zyklustest auf Wegwerf-Worktree (apply → revert → sauber); eigene Reste entfernen (`--loeschen`) |
| `apply_patch.sh` | das Schlichte: `check` / `apply` / `revert` |

## Benutzen

```bash
# 1) Was ist das hier für ein Rechner? (nichts wird geändert)
python3 check_split4.py --baum /pfad/zum/strata --modell /pfad/zum/modell.gguf

# 2) Installieren: prueft, wendet an, baut fuer die Architektur DER Karten, beweist die Kernel
bash install.sh --baum /pfad/zum/strata --selbsttest --testbau

# 3) Vor jedem update.sh: zuruecknehmen, danach wieder apply
bash install.sh --baum /pfad/zum/strata --zurueck
bash install.sh --baum /pfad/zum/strata
```

Der Build braucht CUDA: `-DSTRATA_ENABLE_CUDA=ON -DSTRATA_BUILD_SPLIT=ON -DSTRATA_SPLIT_CARDS="4" -DCMAKE_CUDA_ARCHITECTURES=<cc>`.
(`STRATA_BUILD_SPLIT` allein reicht nicht — ohne `STRATA_ENABLE_CUDA` sagt CMake „needs a Linux CUDA or HIP build, skipped“.)

## Was bewiesen ist und was nicht

* **bewiesen (12.11.2026, Sandbox, 1× A4000 sm_86):** Patch konfliktfrei auf frischer Worktree `7726f80c`
  (15 Dateien; `apply` → `revert` → Baum wieder sauber, und der gelegte Baum unterscheidet sich null Zeilen
  von der Ast-Spitze). `strata-split-4` für sm_86 baut (74 MB).
  `strata-split-selftest` wird für CUDA gebaut und **läuft auf der Karte grün**:
  `device 0: NVIDIA RTX A4000 (sm_86), 48 SMs, 15.6 GiB, 99 KiB shared memory a block` /
  `self-test PASSED in 252 ms: card 0: wmma, expert tile, dense product, dp4a, recurrent step against a scalar reference`.
  CPU-Unit-Tests grün (`split_arch_caps_test`: „13 published capabilities, 32-Spalten-Layout 74372 Bytes, 16-Spalten 57988").
  `tests/split/test_arch_caps_parity.py` hält die Shared-Memory-Zahlen der Kartenregel an die der C++-Tabelle —
  über den Compiler, nicht über eingelesenen Text: „arch_caps-Parität: alle 15 Stufen gleich (32 Spalten ab 70, darunter 16)".
  Die vorhandenen Split-Tests bleiben grün: `split_card_check_test`, `split_selftest_policy_test` (C++),
  `test_split_engine.py` (57 Fälle der Kartenregel), `test_split_hcsplit.py` (9), `test_split_gen_keys.py` (5)
  — die Python-Tests von der Baumwurzel aus mit `PYTHONPATH=.`. `convert_check.py` und `tile_check.py` sind
  manuelle Prüfläufe, die einen Modellpfad wollen, und wurden nicht gelaufen.
* **bewiesen (12.11.2026, Gegenbau für eine andere Architektur):** `strata-split-4` und `strata-split-selftest`
  bauen für **sm_75** (Turing, 64 KiB) konfliktfrei durch (73 MB / 27 MB, 0 Fehler). Der Gegenversuch zeigt, warum:
  wird das 32-Spalten-Layout erzwungen, **scheitert der Build am Compile-Zeitpunkt** mit
  `static assertion failed with "k_gdn_ch_rec asks a card for more shared memory than a block can opt into (src/arch_caps.hpp)"`
  — auf sm_86 ist derselbe Build grün. Die Karte selbst läuft in dieser Sandbox nicht (nur eine sm_86 ist da),
  ein 4×-Turing-Rechner ist damit **gebaut, aber nicht gefahren**.
* **produktiv gefahren (11.11.2026, 2gb):** 4× RTX A4000 sm_86, 106–116 tok/s.
* **nicht gefahren:** vier Turing-Karten (sm_75) — der Patch macht den Build möglich und meldet die Grenze,
  aber ein echter Lauf auf vier 3090 steht aus. Ebenso sm_89, sm_90, sm_120 mit vier Karten.
* Die Engine sagt bei einer Architektur, die Strata nicht gefahren ist, jetzt **in Worten**, was sie kann und
  dass sie experimentell ist (`arch_note`), und prüft die Kernel, bevor das Modell geladen wird.
  `FNX_SELFTEST=1` erzwingt den Test auch auf einer bekannten Karte, `FNX_SELFTEST=0` überspringt ihn.

## Wo der Ast liegt

`pott/strata_lokal`, Branch `agent/hermes-split4-arch`. Mergen auf `main` bleibt wie üblich dem Benutzer oder
Hermes nach Prüfung überlassen.
