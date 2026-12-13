# Overview

lmaudio is a static executable for offline audio synthesis, physical modeling, filtering, effects, and analysis from lmscript. This checkout is the public documentation and examples repository.

- [README gallery](../README.md#gallery) showcases rendered audio and figures from self-checking programs in [examples](../examples/README.md).
- `docs/images/` and `docs/audio/` contain the checked-in gallery assets.
- `scripts/` contains the host installer and the host-flag spelling gate. [Public CI](../.github/workflows/public-ci.yml) defines the validation job.

## Main relationships

- `lmctl-ai/lmctl` provides the lmscript compiler and autorun tooling.
- `lmctl-ai/lmdraw` provides diagram rendering for gallery examples.
- `lmctl-ai/lmplot` renders every gallery figure.
- `lmctlhq/lmaudio` contains the private implementation documented by this checkout.
