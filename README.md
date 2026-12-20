# OH-ASR-Models

Pinned, redistributable speech-recognition model files for the OnlyHuman Roadrunner on-device recognizers.
Browsers fetch a model once, verify its SHA-256 against the value pinned in the app, and cache it locally.
Nothing here is a service: it is static files served by GitHub Pages with `Access-Control-Allow-Origin: *`.

`manifest.json` lists every file with its size, SHA-256, upstream source and licence.

## Vosk small models (Apache-2.0)

Seven official models from <https://alphacephei.com/vosk/models> (licence column: Apache 2.0). Each upstream zip's MD5 was checked against
the publisher's `model-list.json`. The only change is the container: the zip is repacked unchanged as a `.tar.gz`
(deterministic: sorted entries, zeroed mtimes), which is the format `vosk-browser` loads.

| Language | Model | Size |
|---|---|---|
| it | vosk-model-small-it-0.22 | 47 MB |
| en | vosk-model-small-en-us-0.15 | 39 MB |
| de | vosk-model-small-de-0.15 | 44 MB |
| fr | vosk-model-small-fr-0.22 | 40 MB |
| es | vosk-model-small-es-0.42 | 38 MB |
| pl | vosk-model-small-pl-0.22 | 50 MB |
| ru | vosk-model-small-ru-0.22 | 44 MB |

Copyright of each model belongs to Alpha Cephei Inc. See `NOTICE`. These models are not trained or modified by OnlyHuman.
