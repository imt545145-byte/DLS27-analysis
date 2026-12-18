# KPX / FTC / audio static analysis

## KPX and FTC
The Java decompilation does not contain a KPX/FTC decoder. `OfflineProvider26.tryServeAssetPack` only normalizes a requested `.pak` name and streams the matching file with Android `AssetManager.openFd()`; it does not decrypt or unpack it. The actual asset processing is native, primarily in `libDLS27.so`.

The observed package signature is `01 4b 50 58` (`KPX` after a leading version byte). Model, environment, animation, stadium and other assets are in custom containers such as `data/models.pak`, `data/env.pak`, and `data/anims/anims.pak`. Face/head files use custom `.sth`/`.ftc` data.

## Audio
- `.m4a` is standard MP4/AAC and was copied unchanged.
- `.bnk` files begin with `XBNK 03` and contain visible Vorbis markers, but they are not standard Ogg files; they are containerized audio banks. They were copied unchanged, not decrypted or bypassed.
