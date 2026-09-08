# DIKWP-PHYSICS81 NATIVE81 ZERO-PRELOAD ATLAS v1.0.0

Created by Yucong Duan (段玉聪).

This release demotes 81 conventional physics questions to optional aliases and historical navigation. The native core contains only 81 opaque NIDs, the five D/I/K/W/P positions, 405 position payloads, and all 25 directed paths.

## Run

- Open `OPEN_DASHBOARD.html` directly; no network or server is required.
- Read the formal report in `reports/`.
- Validate the core: `python src/validate_native81_physics.py --base .`
- Browse from the command line: `python src/physics81_cli.py summary --base .`
- Run tests: `python -m unittest discover -s tests -v`
- Run browser smoke tests: `python src/smoke_dashboard.py`

## Layer boundary

1. `data/native_core.json` and `data/physics81_native.d81` are the native core. Particle, field, space, time, spacetime, law, cause, measurement, observer, probability, continuum, infinity, universe, solved/open status, discipline and theory names are forbidden as core keys.
2. `data/aliases.json` contains conventional names, preload audits, native rewrites and open residues.
3. `data/references.json` contains external agendas, experiments, papers and author-side exploratory materials. These sources have navigation authority only.

The dashboard defaults to core mode. `append_only=true`, `final_complete=false`, and `FINAL_UNIVERSE_OBJECT=0` are explicit. Internal path closure never constitutes independent experimental confirmation of an external physical theory.

Verified release: 81 records, 405 position payloads, 25 paths, 12/12 unit tests, browser smoke PASS, a 38-page Word report, and zero high/medium/low accessibility findings.
