# Keyboard configuration base
<!-- !ep{type: tangle; }! -->
<!-- !mdtangle{nosourceline: true; }! -->

## Overview

## ZMK 

### ZMK `build.yaml`

```yaml {filename=build.yaml}
# This file generates the GitHub Actions matrix
# For simple board + shield combinations, add them
# to the top level board and shield arrays, for more
# control, add individual board + shield combinations to
# the `include` property, e.g:
#
# board: [ "nice_nano_v2" ]
# shield: [ "corne_left", "corne_right" ]
# include:
#   - board: bdn9_rev2
#   - board: nice_nano_v2
#     shield: reviung41
#
---
include:
  - board: nice_nano_v2
    shield: corne_left
  - board: nice_nano_v2
    shield: corne_right
```

### ZML `config/west.yml`

Per [this post](https://zmk.dev/blog/2025/06/20/pinned-zmk), I need to change `revision`; Seth suggests `v0.3`.

```yaml {filename=config/west.yml}
manifest:
  remotes:
    - name: zmkfirmware
      url-base: https://github.com/zmkfirmware
  projects:
    - name: zmk
      remote: zmkfirmware
      revision: v0.3
      import: app/west.yml
  self:
    path: config
```

### ZMK `.github/workflows/build.yml`

The same post states that I need to change the `.github/workflows/build.yml` file:

```yaml {filename=.github/workflows/build.yml}
name: Build ZMK firmware
on: [push, pull_request, workflow_dispatch]

jobs:
  build:
    uses: zmkfirmware/zmk/.github/workflows/build-user-config.yml@v0.3
```


## tmake

```sh {.notangle}

tmake:

cd %%%vim_tmux_send_filedir%%%
mdtangle %%%vim_tmux_send_filepath%%%

for FNAME in *.tangle.md
    mdtangle "${FNAME}"
cd ..
python ./doctestrunner.py
pylint .
flake8 .

```

## EPMetadata

:Identifier: [00TQMD37]  
:Tags: []  
:Title: [Keyboard configuration base]  
:Format: [Markdown]  
:Originalformat: [Markdown]  
:Created: [2026-12-25]  
:Modified: []  
:Related: []  
