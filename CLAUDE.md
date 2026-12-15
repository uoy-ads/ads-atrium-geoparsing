# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A generic, dataset-agnostic [GATE](https://gate.ac.uk/) application for geoparsing: finding place names in text and linking each one to an entry (ID + lat/lon) in a chosen dataset. The repo ships **no place data**. The user generates a gazetteer from a dataset (GeoNames, Pleiades, English Place-Names, …) and drops it in as `application-resources/gazetteer/locations.lst` (gitignored, along with its `.gazbin` cache).

There is no test suite, linter or CI. Changes are checked by running the app in GATE Developer or through the ELG Docker service (see below).

## Architecture

The pipeline is defined in `application.xgapp` (GATE's XML-serialised application; edit it with care, or ideally in GATE Developer). The processing resources run in this order:

1. Document Reset → ANNIE Tokeniser → ANNIE Sentence Splitter → ANNIE POS Tagger → Noun Phrase Chunker (these produce `Token`, `Split`, `NounChunk` annotations).
2. **Location Gazetteer** (`ExtendedGazetteer` from the `stringannotation` plugin), configured by `application-resources/gazetteer/lists.def` (`locations.lst:location:location`). It produces a `Lookup` annotation for **every** gazetteer match. Each TSV column `key=value` in `locations.lst` becomes a feature on the `Lookup`. This is deliberately high-recall: the README explains why the app does not use an NER model.
3. **Nouns Only** (JAPE, `application-resources/jape/nouns_only.jape`) improves precision. It removes `Lookup`s not within a `NounChunk`, and removes `Lookup`s whose covered text is entirely lowercase.
4. **Minimize Area** (Groovy ScriptPR, `application-resources/groovy/minimize_area.groovy`) does the disambiguation. It groups overlapping `Lookup`s (each group = candidate senses of one mention). Then it picks one per group by greedy local search, minimising the axis-aligned lat/lon bounding-box area of all selected points; longitudes < 0 are shifted by +360. It writes the winners as `Location` annotations (copying all features). The result is a local minimum that depends on the initial picks (the first element of each group). A single group just takes the longest span.

`Location` is the output annotation type. The ELG service exposes only that type (`annotationSelectors: Location` in `elg-service/template/application.yml`).

Notes on the code as it stands:
- `main.jape` is a multiphase grammar that runs `merge_nouns` then `nouns_only`, but the xgapp points the "Nouns Only" PR directly at `nouns_only.jape`. So `merge_nouns.jape` (which merges adjacent `NounChunk`s) is **not** currently in the pipeline.
- The grouping in `minimize_area.groovy` is non-transitive (the in-code comment says so). Chains of A overlaps B overlaps C may split into separate groups.
- The README's cache command misspells the script as `generatreGazBin.groovy`; the real file is `scripts/generateGazBin.groovy`.

## Gazetteer generation (`scripts/`)

Each Python script downloads or reads a dataset and writes `./locations.lst` in the **current directory**, so running scripts one after another overwrites the previous output. Options: `-i/--input`, `-o/--output`.

```
pip install -r scripts/requirements.txt         # bigjson, tqdm
python scripts/geonames_gaz_gen.py              # downloads allCountries.zip
python scripts/pleiades_gaz_gen.py              # downloads pleiades-places-latest.json.gz
python scripts/epn_gaz_gen.py -i <county>.csv   # English Place-Names: manual per-county CSV export, then concatenate the .lst files
mv locations.lst application-resources/gazetteer/
```

Gazetteer line format (TSV; first column is the name, then `key=value` columns that become output features):
```
Athens	id=579885	lat=37.97289279405569	lon=23.72464729876415
```
`lat` and `lon` are required because `minimize_area.groovy` reads them. Avoid adding wide columns (e.g. full URIs): they bloat memory use.

Pre-build the gazetteer cache. Loading a large `.lst` is slow and memory-hungry, and a REST service will time out while it loads. Run this from the repo root:
```
export JAVA_OPTS="-Xmx14G"   # GeoNames needed ~14G
groovy scripts/generateGazBin.groovy application-resources/gazetteer/lists.def false en
```
This writes `lists_c0_en.gazbin` next to `locations.lst`. Once it exists, the `.lst` can be deleted.

## ELG REST service (`elg-service/`)

This packages the customised app into a Docker image built on the ELG `gate-ie-worker` base image. It needs Apache Ant and Docker.

```
cd elg-service
ant build -Ddataset=<dataset>                     # -> build/atrium-geoparsing-<dataset>/
cd build/atrium-geoparsing-<dataset>
docker build . -t ${PWD##*/}:latest
docker run -p 8080:8080 ${PWD##*/}:latest
curl -X POST -H "Content-Type: application/json" \
     --data '{"type":"text","content":"Where is London?"}' http://localhost:8080/process
```

`build.xml` uses GATE's `packagegapp` Ant task to make a self-contained copy of the app and its Maven plugins. It wraps the app in a real-time (timeout) controller via `utils/wrap-in-realtime.xsl`, then fills in the `template/Dockerfile` and `template/application.yml`. Responses use the ELG annotations-response format.
