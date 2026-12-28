# PSD Mockup Maker Bybill — Agent Rules

1. Read `GEMINI.md` and `Skill/mockup/SKILL.md` before building any mockup PSD.
2. Never compile C++ (`cmake`/`ninja`) during a task session.
3. Run Patchy only via `python3 scripts/run_patchy.py scratch/<job>.js`.
4. Avoid inline `python3 -c`, `bash -c`, `eval`, or shell chaining (`&&`/`;`).
5. Always run mask check (`--mask-check`), geometry measurement (`--measure-mask`), grid QA (`--make-grid` with FX temporarily hidden), coverage inspection (`qa_coverage.png` + `qa_coverage_zoom.png`), and final progression strip (`--build-progression`).
6. User prompt instructions always take precedence over defaults.
