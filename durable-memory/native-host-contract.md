# Native host contract

The public examples follow the renamed native host flags. Commit `651ad88` migrated the callers while preserving synthesis bodies and gallery assets, and `39976c0` tightened the [spelling gate](../scripts/check-host-flag-spelling.py) to catch old spellings.

Commit `6a36c04` moved the examples to `run_lmcode` for executing the compiled block. Use current checked-in examples such as [FM bell spectrum](../examples/fm_bell_spectrum.lms) for the calling pattern.
