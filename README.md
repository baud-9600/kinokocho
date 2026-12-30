<img src="screenshots/icon-512.png" width="96" alt="">

# Mushroom Journal

A field journal for writing a mushroom down properly while you stand over it, and working out what it might be later. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 12 or later.

| | | | |
|---|---|---|---|
| ![The journal](screenshots/1-journal.png) | ![A question in the key](screenshots/2-key.png) | ![This month](screenshots/3-month.png) | ![A mushroom's page](screenshots/4-candidate.png) |

## Features

- **Record:** what you can see, in any order, with notes and photographs.
- **Narrow down:** a list of what is not yet ruled out, never an answer.
- **This month:** what is about, including the ones that hurt people.
- **Mushroom pages:** looks, season, place and what it is confused with.
- **Ask someone:** share a find as text and photographs.
- **Backup:** save the whole journal to a zip and read it back.
- **Offline:** everything works with no signal.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Good to know

- **It does not tell you what a mushroom is, and it will never tell you whether one is edible.** Never eat a mushroom because of this app.
- Nothing in the guide has been checked by a mycologist. Take your find to a person who knows fungi.
- The guide covers Southern Appalachia only, for now.

## Install

Download [kinokocho.apk](https://github.com/wanderwildwood/kinokocho/releases/latest/download/kinokocho.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium).

## Privacy

The app has no internet permission. A find leaves the phone only when you share it or save a backup. Approximate location is asked for only if you press the button that adds it. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleRelease
```

Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

Most whole-mushroom drawings are traced from public-domain plates by C. H. Peck, Sowerby, Bresadola, Bulliard, Cooke, Walty and others, each listed in [plate-sources.json](tools/plate-sources.json). Names are checked against GBIF and iNaturalist. Interface with Mudita's [MMD](https://github.com/mudita/MMD). The chanterelle icon is the author's own drawing.

[GPL-3.0-only](LICENSE). Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
