# render-runner

Public workflow, private output. This repo holds no code and no films.

How it works: `.github/workflows/film.yml` clones the private renderer through a
read-only deploy key held as a secret, renders the film in four shard jobs on
ubuntu-24.04 runners, joins and verifies the segments, and pushes one finished
file to a release in the private films repository. Nothing is ever uploaded as a
workflow artifact, because artifacts on a public repo are downloadable by anyone
with the URL.

Credentials: two secrets, each scoped as narrowly as the job needs. The deploy
key is read-only on the renderer repo. The upload token is limited to the films
repo with Contents read and write. The workflow keeps the token in one place, so
rotating it is a single edit, and every job starts with a preflight that stops
with a message naming the credential when one is missing or expired.

Verification inside the run: per-shard frame count, joined frame count against
the expected total, joined duration, freezedetect and blackdetect, then a
sha256 comparison after downloading the published file back.

## Untested scaffolding

The `notify` job has never fired. It opens an issue when the run fails, and it
exists so a failure has somewhere to surface, but nothing watches that issue
yet. Until a scheduled check reads this repo's issues, a red run here is seen by
nobody. Treat it as unfinished, not as an alarm.

## Status

Proven end to end with the benchmark stand-in renderer, not with the production
renderer. See run 51504927652. The production renderer has not been run through
this yet, and its own logging is expected to need the same leak checks repeated.
