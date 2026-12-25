# CLAUDE.md

Notes for people and coding agents who work on this repository.

## What it is

MAGIC (ICRA 2025): one-shot transfer of a manipulation strategy to new objects. A contact point of one
demonstration is matched on a new object in two stages: global (DINOv2 ViT-B/14 patch features, 12 rotations of
the target image) and local (radius and sign of the curvature of the image edge). The matched local frame gives
the pose of the new object; SAPIEN 2 checks it and mplib plans the motion of a Panda arm. No training.

## Layout

- `scripts/{scooping,hanging,hooking}.py`: one case per call. `--with_robot 0` moves the object alone ("FG" in the
  paper), `--with_robot 1` (default) grasps it with the arm. The top 3 candidates are tried in order.
- `magic/match.py`: `match` (hanging, hooking), `double_match` (scooping); `magic/curvature.py`: local stage.
- `image_features/`: DINOv2, SD-DINO and DIFT extractors; `third_party/` is only for SD-DINO.
- `env/`: scenes and `is_success()` of each task. `SKIP_MUGS_AND_REASONS` leaves 134 of 201 mugs (as in the paper).
- `manipulation_utils/`: grasp sampler, planning, controllers.
- Output goes to the current folder: `results/`, `alignment_results/`, `videos/`, `video/` (hanging), `mesh_cache/`.
- `hanging.py` reuses `alignment_results/hanging_<desc>/<id>` when it exists; the other two always match again.

## Docker

See the header of `Dockerfile`. `docker/fetch_assets.sh` gets the authors' assets, `docker/demo.py` runs README
cases, `docker/benchmark.py` the cases of Table I (can be resumed), `docker/summarize.py` compares with the paper,
that contains `assets` and `reference`; `benchmark.py` makes `$MAGIC_OUT/work` for this.

## Things to know

- Without `--save_video 1`, `scooping.py --with_robot 1` opens a SAPIEN window and needs a display.
- The planning limit (`--timeout 60`) is wall-clock time, so Arm results can depend on the speed of the machine.
- The choice of the tool for hooking (paper, Table I) is not in the scripts; `docker/tool_scores.py` tests the full score with every weight.
- `patch_match` normalises along the image rows (`dim=1` of a (C, H, W) tensor), not the channels; `tool_scores.py --channels 1` changes it in memory.
