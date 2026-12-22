# Minimal obstructions to one-sided decay with identical endpoint ranks

Atsuo Sadahiro · [Hexagon 2612.05686v1](https://hexagonmath.org/2612.05686v1) · Verification package v1.0.0

Extract QSPACE-Foundations-P3-v1.0.0.zip and work in the extracted directory. The submitted source is main.tex. The seven Python programs and run.sh come from the F175 audit and were distributed separately from the submission. The mathematical text of lines 25–335 agrees with that audit. See the manuscript for proofs and AI disclosure. ChatGPT generated the manuscript, arguments and checks. Independent proof verification remains open.

## Reproduce the checks

Tested with CPython 3.12.16 on Linux. Use a clean virtual environment and leave Python assertions enabled.

```sh
sha256sum -c SHA256SUMS
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install -r requirements.txt
sh run.sh > replay.txt
diff -u results.txt replay.txt
```

The manifest inside the archive covers the extracted files. The one alongside the archive covers the ZIP. Floating-point output can vary across platforms. Check the exit status and inspect any differences.

- check.py and control.py verify symbolic identities and signed minors.
- ranks.py tests all 8,192 subsets in each 13-row family and single deletions for p = 1 through 8.
- seam.py tests lift and Fourier identities. bilateral.py checks the signed comparison.
- stress.py tests additional configurations and negative controls. precision.py rechecks the small singular value in a 43-row example at 70-digit precision.

The reference run matched the F175 log byte for byte. Finite diagnostics do not certify continuous estimates or construct an infinite tail.

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.
