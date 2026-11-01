All of these are optional. Admins set them up in *Administration › Server › AI*, where each tool (tagging, translation, comics) is **Off**, **Local** or **API**.

## Local or API

- **Local** runs models on your server, so nothing leaves it and there's no cost per image. Choose a speed, and the server downloads the model and keeps it working. Memory is freed after 10 idle minutes.
- **API** sends the work to any OpenAI-compatible address, hosted or on your network, such as Ollama, LM Studio or llama.cpp. Each tool has its own address, model and key. Thumbnails of posts, text being translated and comic pages go to that address, and tagging and comics need a model that reads images.

## Local speeds

| Speed | Runs |
|---|---|
| Fast | The most accurate model that answers within 1 s on this machine. Greyed out when none does. |
| Balanced | The most accurate model within 5 s, or else the quickest one |
| Accurate | The most accurate high-accuracy model within 30 s. Greyed out when none does. |

Speeds are measured on your machine. Under *Models* you can also install, remove or choose a specific model. Downloads range from about 240 MB to over 3 GB, and models take roughly 0.5 to 5.7 GB of memory: see the [table of models](https://github.com/FilipNone/StarBooru/blob/main/docs/deployment.md#local-ai).

A [graphics card](Installation#graphics-cards) helps, but isn't needed.

## Tag suggestions

*Suggest tags* in the tag editor shows chips to add, marks tags that are new, and suggests a rating when the model gives one. Optionally, new uploads get tagged in the background.

## Text in images

Tesseract on the server reads the text in still images after upload, and in older ones at each start. It isn't an AI model and needs no setup in Docker, where the image includes English and Japanese.

- The viewer shows the text with *Copy*. With an API or local translation set up, it also offers *Translate* into the app's language.
- `text:word` searches it. See [Searching](Searching#text-in-images).
- GIFs and videos aren't read.

For more languages, add the `tesseract-ocr-*` package in the `Dockerfile` and set `STARBOORU_OCR_LANGS`. `STARBOORU_OCR=off` turns it off.

## Comics and manga

The translate button on the image finds each balloon, caption and sound effect, translates it into the app's language and draws it over the page. Press it again to toggle, and hover a balloon to see the original. Each page is translated once per language and kept.

To translate new uploads automatically, set *Translate new comics to*. OCR has to be on, and older posts aren't translated in bulk.

Quality depends on the model. Small local models can miss text or place boxes loosely, and long webtoon strips are shrunk, so their text may be too small to read.

## Not available yet

Similar-image search by content, upscaling and background removal.
