# render-runner

Public workflow, private output. This repo holds no code and no films.

How it works: a workflow clones the private renderer through a read-only deploy
key held as a secret, renders the film in parallel slices on ubuntu-24.04
runners, joins and verifies the slices, and pushes one finished file to a
release in the private films repository. Nothing is ever uploaded as a workflow
artifact, because artifacts on a public repo are downloadable by anyone with the
URL.

Credentials: two secrets, each scoped as narrowly as the job needs. The deploy
key is read-only on the renderer repo. The upload token is limited to the films
repo with Contents read and write. Every job starts with a preflight that stops
with a message naming the credential when one is missing or expired.

## film-real: the production route

`.github/workflows/film-real.yml`, display name `film-real`. It runs whatever
slice script the caller names, so it is not tied to one film or one channel.

The slice script contract: `python3 <slice_script> <start_frame> <stop_frame>
<out.mp4>`, run with the working directory set to `film_dir`. It must write an
H.264 MP4 of exactly `stop_frame - start_frame` frames, containing only that
frame range, and it must be self-contained: no files shared with other slices,
because slices run on different machines.

Inputs (all optional, all strings, defaults keep the offside film working):

| input | default | meaning |
|---|---|---|
| `film_dir` | `np99` | directory in the private repo holding the renderer bundle |
| `slice_script` | `render_segment.py` | script inside `film_dir` with the contract above |
| `total_frames` | `4724` | exact frame count of the finished film |
| `end_seconds` | `196.85` | exact duration in seconds, asserted within 0.15 s |
| `shards` | `4` | number of even slices, used only when `shot_table` is empty |
| `shot_table` | empty | JSON array of frame boundaries, e.g. `[0,1181,2362,3543,4724]` |
| `output_name` | `film` | asset name of the finished film, no extension |

A `shot_table` lets you cut on shot boundaries instead of even frame counts, so
one slice is not stuck with the slowest material. It must start at 0, end at
`total_frames` and increase; the plan job refuses anything else before a runner
starts.

Note: input values are shown on this public run page. Keep `output_name`
content-free.

Verification inside the run: every slice asserts its own frame count, the join
asserts the total frame count and the duration, then freezedetect, blackdetect,
and a sha256 comparison after downloading the published file back. A failure
opens an issue in this repo.

## film: the bench route

`.github/workflows/film.yml`, display name `film`. Same machinery against the
stand-in renderer (`render_bench.py`) with a fixed 4049-frame target. Kept
because it is the cheap way to prove the plumbing after a credential change.

## probe-render

`.github/workflows/probe-render.yml`, display name `probe-render`. Renders a few
frames and one composite slice, and prints what a frame costs on that machine.
Run it before quoting a render time for new material.

## Untested scaffolding

The `notify` job has never fired on a real failure of the production route. It
opens an issue when a run fails, and it exists so a failure has somewhere to
surface, but nothing watches that issue yet. Until a scheduled check reads this
repo's issues, a red run here is seen by nobody.

## Status

`film.yml` is proven end to end with the bench stand-in: run 6, 4049/4049 frames,
168.708 s, both detectors clean, sha256 round trip intact, and no private repo
name or token in any job log.

`film-real` is green on the real offside film: 4724/4724 frames, 196.833 s,
narration muxed, sha256 round trip intact, about five minutes wall on four
runners against eleven on one core.

Picking this up cold: the private source repo has `NEXT.md` at its top level -
inputs, the slice-script contract, what the run asserts, the 25 MiB ceiling and
the encoded-quarters trap, and what has and has not been proven.
