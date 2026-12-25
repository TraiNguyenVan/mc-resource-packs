# mc-resource-packs

Custom Java Edition resource packs. Each top-level directory is a pack with a
`pack.mcmeta` and vanilla `assets/` layout inside it.

## Packs

| Pack | Replaces |
| --- | --- |
| `server-additional-features-pack` | anime character cat models and cat ambient sounds, creeper fuse, and generic explosion sounds |

The source audio recordings remain at the repository root; the pack contains stereo 48 kHz
high-quality Vorbis copies under its `assets/minecraft/sounds/` directory.

The animated cat models require Entity Model Features (EMF) and Entity Texture Features (ETF). The pack targets Minecraft Java 26.4.1 (resource pack format 104.0). Adult cats and kittens use matching character skins for each cat variant. The Emilia and Megumin skin arm textures were adapted from classic to slim arms.

### Cat skin credits

| Cat variant | Character | Skin creator |
| --- | --- | --- |
| tabby | Arya | [aricore](https://www.planetminecraft.com/skin/alya-mikhailovna-kujou-ashhfir/) |
| black | Nezuko | [blluberrisms](https://www.planetminecraft.com/skin/anime-nezuko/) |
| red | Marin | [m3wk4](https://www.planetminecraft.com/skin/marin-kitagawa-6220894/) |
| siamese | Rem | [blsmf](https://www.planetminecraft.com/skin/rem-6672772/) |
| british_shorthair | Frieren | [SubarashI](https://www.planetminecraft.com/skin/frieren-6523061/) |
| calico | Fern | [Aerois](https://www.planetminecraft.com/skin/fern-sousou-no-frieren-6395973/) |
| persian | Emilia | [kooxy](https://www.planetminecraft.com/skin/emilia-rezero/) |
| ragdoll | Asuna | [CadeMeuCachorro](https://www.planetminecraft.com/skin/progressive-asuna/) |
| white | Miku | [Sophei](https://www.planetminecraft.com/skin/miku-4892896/) |
| jellie | Megumin | [fubukaze](https://www.planetminecraft.com/skin/konosuba-megumin/) |
| all_black | Yor | [Anthracycline](https://www.planetminecraft.com/skin/yor-forger-spy-x-family-6185770/) |

## Build

```sh
./build.sh server-additional-features-pack 1.0.0
# -> dist/server-additional-features-pack-1.0.0.zip
```

Bump to a new version string for every republish so CDN caches do not serve a
stale file from the same URL.

Releases are built and published by GitHub Actions (`.github/workflows/release.yml`)
on `v*` tag pushes or `workflow_dispatch` (`pack` and `version` inputs). The workflow
attaches `<pack>-<version>.zip` to the `v<version>` GitHub Release and refuses to
overwrite an asset with different contents.

sound file conversion (reference):

```sh
ffmpeg -ss <start> -t <len> -i <video> -map 0:a \
  -af "highpass=f=80,lowpass=f=16000,loudnorm=I=-18:TP=-1.5:LRA=7,afade=t=in:d=0.015,afade=t=out:st=<len-0.015>:d=0.015" \
  -ac 1 -ar 32000 -vn <out>.ogg
```

Pack sounds use mono OGG Vorbis; each file declares its sample rate in the OGG header.
