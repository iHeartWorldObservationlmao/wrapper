# Apple Music Android FairPlay libraries — armeabi-v7a

Extracted from `com.apple.android.music` v5.2.1 (build 1545), `split_config.armeabi_v7a.apk`,
downloaded from apkmirror.com. These are Apple's **official, signed** Android app's native
libraries — not modified in any way, just pulled out of the APK's own `lib/armeabi-v7a/` folder.

Layout follows the same `rootfs/system/lib*` convention as
[WorldObservationLog/wrapper](https://github.com/WorldObservationLog/wrapper) (which mirrors the
`lib64`/arm64 build) — this is the `lib` (32-bit, armeabi-v7a) equivalent, for devices with no
arm64 support at all (e.g. first/second-gen Fire TV Sticks).

## Files and their SHA-256

```
ec1d53e5aebd64473ee3014bbea6cbb1b216e2ac7dcf065a03abedcad5a76ecc  libBlocksRuntime.so
4432a1a89cf2076f1b63328c072c4e188790e1ea7349a4197eefd06dd454e50a  libCoreADI.so
04c87ad81cb79dfd4893f1e2c174d567feed48c1bd93d618ff73f04e4f53cdb9  libCoreFP.so
e2820105d3fa9667f5cceff85550d3ad5360e7f04007349900bbd7ce9d038690  libCoreFoundation.so
eef76d93f0ed8a3a2fd580a89bca74320b96b14889fce1a34d896eb2747e03d9  libCoreLSKD.so
ba5cdd49dedd6c18a771e4a87330559d0d82a1099a0fd2b26e704bfc490cdacf  libandroidappmusic.so
c2b3f4fd8523deb930b272ef230134cd9500dbf6c6c71cb1f3ecf6eae21417ea  libc++_shared.so
c3d22ef764648ea12bc6a070dba7d562d9e45f9f0d1e9291bcc7843c5e768ac3  libcurl.so
2d4e1b4ea4381d270e9fd2cb6c0f81dc9ff2f13eb0e7deda093d78efa4cef083  libdaapkit.so
690fc16fddf2561c05da169d37a8bdb161c1892d674a5a5050911db1b5cced9f  libdispatch.so
2f28d7bbd65dd02a8c1ca4fdf56b81d4b83ad9bcb3b20d18416a5ce69147d5cf  libicudata_sv_apple.so
3629a3e108bae09706620db165746ce3fc30b95df819f09d5c9c88bc14fd951c  libicui18n_sv_apple.so
a5e406ecc22061f5b7ee924b8aad5c1ad37046be23e9162dbe925d369aff870b  libicuuc_sv_apple.so
8997572ed1768dd1c791a0fc3739650d5edf55f78276f706723404fa0d04c0b9  libmedialibrarycore.so
238529d4aa793e7fa2987f59f740a86e040afdbc44f01efa83083404509f3906  libmediaplatform.so
5ada0869d4abeff5828c0109ecca4b12a280c4f524bc17ac484976ac2fa44457  libstoreservicescore.so
b27eb92d09f0159c1b0a371424103f3a79566a8c8302570cca0645832a7dda85  libxml2.so
```

Not included (present in the split APK but not needed — Apple's own app telemetry/UI, unrelated
to FairPlay or playback): `libandroidx.graphics.path.so`, `libcrashlytics*.so` (4 files),
`librenderscript-toolkit.so`. Also not included: `libc.so` — that's Android's own bionic libc,
already on the device; only needed by Lyra because it runs on glibc Linux via libhybris, not us.

## What to do with this

1. Merge `rootfs/` into your fork of WorldObservationLog/wrapper (or wherever you end up hosting
   it) at the same path depth their `lib64` folder uses, just under `lib` instead.
2. Tell Claude the fork's URL + the commit it's pinned at, same as the existing
   `android/fairplay-libs.lock` convention in the Lyra repo — the app's fetch code needs an exact
   pinned commit + these hashes, not a moving branch.
