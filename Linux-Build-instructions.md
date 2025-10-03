## Clone this repo.
```bash
john@ubuntu01:~/code$ gh repo clone drescherjm/testQtBasicUtils
Cloning into 'testQtBasicUtils'...
remote: Enumerating objects: 140, done.
remote: Counting objects: 100% (140/140), done.
remote: Compressing objects: 100% (97/97), done.
remote: Total 140 (delta 55), reused 119 (delta 37), pack-reused 0 (from 0)
Receiving objects: 100% (140/140), 39.08 KiB | 2.44 MiB/s, done.
Resolving deltas: 100% (55/55), done.
john@ubuntu01:~/code$
```
## Create the build folder.
```bash
john@ubuntu01:~/code$ mkdir testQtBasicUtils/build
john@ubuntu01:~/code$
```
## Change directory to the build folder.
```bash
john@ubuntu01:~/code$ cd testQtBasicUtils/build
john@ubuntu01:~/code/testQtBasicUtils/build$
```
## This project has a CMakePresets.json with several presets that can make the initial settings less work.
We can see the following:
```bash
john@ubuntu01:~/code/testQtBasicUtils/build$ cmake -S .. --list-presets
Available configure presets:

  "qt5-vcpkg-ninja"
  "qt6-vcpkg-ninja"
```

For this demo we will choose **qt5-vcpkg-ninja**

## Configure with cmake using the presets.
```bash
john@ubuntu01:~/code/testQtBasicUtils/build$ cmake -S .. --preset qt5-vcpkg-ninja
Preset CMake variables:

  CMAKE_TOOLCHAIN_FILE:FILEPATH="/home/john/code/testQtBasicUtils/../vcpkg/scripts/buildsystems/vcpkg.cmake"
  SELECT_QT_VERSION="Qt5"
  VCPKG_MANIFEST_FEATURES="qt5"
  VCPKG_MANIFEST_INSTALL="ON"
  VCPKG_MANIFEST_NO_DEFAULT_FEATURES="ON"

-- VCPKG_MANIFEST_FEATURES=qt5
SELECT_QT_VERSION=Qt5
-- Current=Qt5 Last=Qt5
-- Running vcpkg install
Detecting compiler hash for triplet x64-linux...
Compiler found: /usr/bin/c++
The following packages will be built and installed:
  * at-spi2-core:x64-linux@2.44.1#3
  * boost-assert:x64-linux@1.88.0
  * boost-bimap:x64-linux@1.88.0
  * boost-bind:x64-linux@1.88.0
  * boost-cmake:x64-linux@1.88.0
  * boost-concept-check:x64-linux@1.88.0
  * boost-config:x64-linux@1.88.0
  * boost-container-hash:x64-linux@1.88.0
  * boost-core:x64-linux@1.88.0
  * boost-describe:x64-linux@1.88.0
  * boost-detail:x64-linux@1.88.0
  * boost-function:x64-linux@1.88.0
  * boost-function-types:x64-linux@1.88.0
  * boost-functional:x64-linux@1.88.0
  * boost-fusion:x64-linux@1.88.0
  * boost-headers:x64-linux@1.88.0
  * boost-integer:x64-linux@1.88.0
  * boost-io:x64-linux@1.88.0
  * boost-iterator:x64-linux@1.88.0
  * boost-lambda:x64-linux@1.88.0
  * boost-move:x64-linux@1.88.0
  * boost-mp11:x64-linux@1.88.0
  * boost-mpl:x64-linux@1.88.0
  * boost-multi-index:x64-linux@1.88.0
  * boost-optional:x64-linux@1.88.0
  * boost-predef:x64-linux@1.88.0
  * boost-preprocessor:x64-linux@1.88.0
  * boost-smart-ptr:x64-linux@1.88.0
  * boost-static-assert:x64-linux@1.88.0
  * boost-throw-exception:x64-linux@1.88.0
  * boost-tuple:x64-linux@1.88.0
  * boost-type-traits:x64-linux@1.88.0
  * boost-typeof:x64-linux@1.88.0
  * boost-uninstall:x64-linux@1.88.0
  * boost-utility:x64-linux@1.88.0
  * brotli:x64-linux@1.1.0#1
  * bzip2[core,tool]:x64-linux@1.0.8#6
  * cmake-modules:x64-linux@1.0.0 -- /home/john/code/testQtBasicUtils/vcpkg/ports/cmake-modules
  * dbus[core,systemd]:x64-linux@1.16.2#2
  * dirent:x64-linux@1.26
  * double-conversion:x64-linux@3.3.1
  * egl-registry:x64-linux@2024-01-25
  * expat:x64-linux@2.7.3
  * fontconfig:x64-linux@2.15.0#4
  * freetype[brotli,bzip2,core,png,zlib]:x64-linux@2.13.3
  * gettext[core,tools]:x64-linux@0.22.5#3
  * gettext-libintl:x64-linux@0.22.5#4
  * glib:x64-linux@2.84.2#2
  * gperf:x64-linux@3.3
  * harfbuzz[core,freetype]:x64-linux@11.3.3
  * libcap:x64-linux@2.73#1
  * libffi:x64-linux@3.5.2
  * libiconv:x64-linux@1.18#2
  * libjpeg-turbo:x64-linux@3.1.2
  * liblzma:x64-linux@5.8.1
  * libmount:x64-linux@2.40
  * libpng:x64-linux@1.6.50
  * libsystemd:x64-linux@257.8
  * libuuid:x64-linux@1.0.3#15
  * libwebp[core,libwebpmux,nearlossless,simd]:x64-linux@1.6.0#1
  * libxcrypt:x64-linux@4.4.38#1
    linuxdeployqt[core,qt5]:x64-linux@10.1.5 -- /home/john/code/testQtBasicUtils/vcpkg/ports/linuxdeployqt
  * lz4:x64-linux@1.10.0
  * opengl:x64-linux@2022-12-04#3
  * opengl-registry:x64-linux@2024-02-10#1
  * openssl:x64-linux@3.5.3
  * pcre2[core,jit,platform-default-features]:x64-linux@10.46
  * pkgconf:x64-linux@2.5.1#2
  * pthread:x64-linux@3.0.0#2
  * pthreads:x64-linux@3.0.0#14
    qt-basic-utils[core,qt5]:x64-linux@3.0.0-git -- /home/john/code/testQtBasicUtils/vcpkg/ports/qt-basic-utils
    qt5-base[core,openssl,sqlite3plugin]:x64-linux@5.15.17#2
  * qt5-declarative[core,platform-default-features]:x64-linux@5.15.17
  * qt5-imageformats[core,tiff,webp]:x64-linux@5.15.17
  * qt5-svg:x64-linux@5.15.17
    qt5-tools:x64-linux@5.15.17#1
  * qt5-x11extras:x64-linux@5.15.17
  * qxt[core,qt5]:x64-linux@7.0.0-git -- /home/john/code/testQtBasicUtils/vcpkg/ports/qxt
  * sqlite3[core,json1]:x64-linux@3.50.4
  * tiff[core,jpeg,lzma,zip]:x64-linux@4.7.1
  * vcpkg-boost:x64-linux@2025-03-29
  * vcpkg-cmake:x64-linux@2024-04-23
  * vcpkg-cmake-config:x64-linux@2024-05-23
  * vcpkg-cmake-get-vars:x64-linux@2025-05-29
  * vcpkg-make:x64-linux@2025-09-29
  * vcpkg-pkgconfig-get-modules:x64-linux@2024-04-03
  * vcpkg-tool-meson:x64-linux@1.9.0#1
  * zlib:x64-linux@1.3.1
  * zstd:x64-linux@1.5.7
Additional packages (*) will be modified to complete this operation.
Restored 89 package(s) from /home/john/.cache/vcpkg/archives in 11 s. Use --debug to see more details.
Installing 1/89 vcpkg-cmake-config:x64-linux@2024-05-23...
Elapsed time to handle vcpkg-cmake-config:x64-linux: 229 us
vcpkg-cmake-config:x64-linux package ABI: 24dc66faef658064a79ddb14c49ddd403df182cf8bbd2f810bb16bd987e3f32e
Installing 2/89 vcpkg-cmake:x64-linux@2024-04-23...
Elapsed time to handle vcpkg-cmake:x64-linux: 150 us
vcpkg-cmake:x64-linux package ABI: 7e81ead7a6086e73fd31b1b8e3419bc7e2ed76f8c4bb1442548a5e1fbc8a7640
Installing 3/89 sqlite3[core,json1]:x64-linux@3.50.4...
Elapsed time to handle sqlite3:x64-linux: 330 us
sqlite3:x64-linux package ABI: d41b5deebe7c3ace51f76c03d17907659635880705b79d54f02d41198e1f9b0e
Installing 4/89 vcpkg-cmake-get-vars:x64-linux@2025-05-29...
Elapsed time to handle vcpkg-cmake-get-vars:x64-linux: 167 us
vcpkg-cmake-get-vars:x64-linux package ABI: c41d8f57d1f00b400914ed3bdd9bb4d16622d88c85a8247d2c55761ba98c96c5
Installing 5/89 openssl:x64-linux@3.5.3...
Elapsed time to handle openssl:x64-linux: 1.47 ms
openssl:x64-linux package ABI: a5c1425c65ae02027540c729d49435e34b1f3a8eb60faeee9c6f1f165c90aa09
Installing 6/89 zlib:x64-linux@1.3.1...
Elapsed time to handle zlib:x64-linux: 327 us
zlib:x64-linux package ABI: 23e8b871c4b80f56bd539e660a215baa5f7c89d144c82a5adb8265f60a181273
Installing 7/89 vcpkg-tool-meson:x64-linux@1.9.0#1...
Elapsed time to handle vcpkg-tool-meson:x64-linux: 255 us
vcpkg-tool-meson:x64-linux package ABI: 2e05dc3dbfb637f3f940c6ec75c8988c7253eabcc889b8934802b4bed9e8447e
Installing 8/89 pkgconf:x64-linux@2.5.1#2...
Elapsed time to handle pkgconf:x64-linux: 416 us
pkgconf:x64-linux package ABI: db5d5d69d1b5d6a70af929748d13c2a3d867726bae402480acd72ccee0b890ea
Installing 9/89 vcpkg-pkgconfig-get-modules:x64-linux@2024-04-03...
Elapsed time to handle vcpkg-pkgconfig-get-modules:x64-linux: 231 us
vcpkg-pkgconfig-get-modules:x64-linux package ABI: 6057ae6e15d4c2189e61d4e3b8a2a532c2ae1c8db004697ed2b67ae13ab923cb
Installing 10/89 pcre2[core,jit,platform-default-features]:x64-linux@10.46...
Elapsed time to handle pcre2:x64-linux: 1.41 ms
pcre2:x64-linux package ABI: d2ce5ecc167fde0bac52c888ea65ebe8555fa2a905b905e018c5fc9d3feac1f5
Installing 11/89 egl-registry:x64-linux@2024-01-25...
Elapsed time to handle egl-registry:x64-linux: 390 us
egl-registry:x64-linux package ABI: 2fd1bf4ac71764f3a0425c4572377bc6e1ecdbd802193fdbf36909489bed420c
Installing 12/89 opengl-registry:x64-linux@2024-02-10#1...
Elapsed time to handle opengl-registry:x64-linux: 600 us
opengl-registry:x64-linux package ABI: 840cd440cbf2374b119f5b5706a11e7de2cf116e379152ee3c2c1c0e9293e122
Installing 13/89 opengl:x64-linux@2022-12-04#3...
Elapsed time to handle opengl:x64-linux: 293 us
opengl:x64-linux package ABI: d16ce95ba9b7f043cee6eaa80678b83e5bc630342aacafa7ad8a9e6c8186e732
Installing 14/89 libpng:x64-linux@1.6.50...
Elapsed time to handle libpng:x64-linux: 574 us
libpng:x64-linux package ABI: 1f13bcba96e7ef9c0252566fbac9e801a991a3c7d7c6ed92c5a78c3d9556a93e
Installing 15/89 libjpeg-turbo:x64-linux@3.1.2...
Elapsed time to handle libjpeg-turbo:x64-linux: 579 us
libjpeg-turbo:x64-linux package ABI: e6dc70144b49c29828f3cc963d4a1bcf1d84a2161647fbc5692e4a54b51e792e
Installing 16/89 bzip2[core,tool]:x64-linux@1.0.8#6...
Elapsed time to handle bzip2:x64-linux: 523 us
bzip2:x64-linux package ABI: 4a444549f6d0d456b7c02e138e8c0ed0c2c0f1c7190705571fe7e7f5cd0883ba
Installing 17/89 brotli:x64-linux@1.1.0#1...
Elapsed time to handle brotli:x64-linux: 692 us
brotli:x64-linux package ABI: 6f5540bb7aec5ad0cef357eb0f22b309047b5be4ed74dcc51748bc5fab845a3f
Installing 18/89 freetype[brotli,bzip2,core,png,zlib]:x64-linux@2.13.3...
Elapsed time to handle freetype:x64-linux: 1.04 ms
freetype:x64-linux package ABI: aee202d55b7d4103fce4be1cf399913baca3519077da1e2b717e12267adab59a
Installing 19/89 harfbuzz[core,freetype]:x64-linux@11.3.3...
Elapsed time to handle harfbuzz:x64-linux: 853 us
harfbuzz:x64-linux package ABI: 9bd7d68e4d633d32ab40aaf7b214ebb36851dd992f3dc092091c0789886cc70b
Installing 20/89 pthreads:x64-linux@3.0.0#14...
Elapsed time to handle pthreads:x64-linux: 406 us
pthreads:x64-linux package ABI: bc389d917e9f20369d3675865b4ea483d02720719bc6c854821e5fd09406b951
Installing 21/89 pthread:x64-linux@3.0.0#2...
Elapsed time to handle pthread:x64-linux: 409 us
pthread:x64-linux package ABI: 3ce00a143cdca892a9130989fbede8a9cee5aadbc11504807d801d4b02f354b1
Installing 22/89 libuuid:x64-linux@1.0.3#15...
Elapsed time to handle libuuid:x64-linux: 558 us
libuuid:x64-linux package ABI: e06284745cb88fb618021515184fad1be3ce6cf5e14b484bb220dc3bc352f795
Installing 23/89 libiconv:x64-linux@1.18#2...
Elapsed time to handle libiconv:x64-linux: 447 us
libiconv:x64-linux package ABI: c875bebb198f143eca952d0a57752a2d4ed2f15f8c5604854208bb2e8991ae54
Installing 24/89 vcpkg-make:x64-linux@2025-09-29...
Elapsed time to handle vcpkg-make:x64-linux: 510 us
vcpkg-make:x64-linux package ABI: 49570c0a205e491b1b729c23ead6892ef242693c9b46f6887e313fd0f1a710f7
Installing 25/89 gperf:x64-linux@3.3...
Elapsed time to handle gperf:x64-linux: 515 us
gperf:x64-linux package ABI: 4c04093f54f8e7c55ca787c3d8844c6c12a58618423dc94075730ac310c40a6b
Installing 26/89 expat:x64-linux@2.7.3...
Elapsed time to handle expat:x64-linux: 621 us
expat:x64-linux package ABI: cfd3c72da5c637490f054d1db37d05f9a35b06a062419e1fee4f93b16e6e70d0
Installing 27/89 dirent:x64-linux@1.26...
Elapsed time to handle dirent:x64-linux: 448 us
dirent:x64-linux package ABI: ad2ac284bf2027b4204ea07002d13fc2e88ae26aac2c2bf218a235d966d81459
Installing 28/89 fontconfig:x64-linux@2.15.0#4...
Elapsed time to handle fontconfig:x64-linux: 1.15 ms
fontconfig:x64-linux package ABI: be221b99044bfa8e0f633353ab896e4a901eac04a42e82bea3af0bb50a629855
Installing 29/89 double-conversion:x64-linux@3.3.1...
Elapsed time to handle double-conversion:x64-linux: 725 us
double-conversion:x64-linux package ABI: 9ec96324a453716225d489ff4968038c24fa4cf657514ae6b58d5aa85588c531
Installing 30/89 zstd:x64-linux@1.5.7...
Elapsed time to handle zstd:x64-linux: 688 us
zstd:x64-linux package ABI: 84e87b586617d7a226f271bf00c6ac02f605f4672b239da9ae7245fbea0b9d26
Installing 31/89 lz4:x64-linux@1.10.0...
Elapsed time to handle lz4:x64-linux: 708 us
lz4:x64-linux package ABI: 630b4e627f0e43da6168d0e9dc174190f403df19f532acda6171c9a42732c5e5
Installing 32/89 libxcrypt:x64-linux@4.4.38#1...
Elapsed time to handle libxcrypt:x64-linux: 814 us
libxcrypt:x64-linux package ABI: 4dd64e9afdd8a9b20b1f8df3ad28bc3f79c17e4af7150f4ab1565a9cef29e744
Installing 33/89 libmount:x64-linux@2.40...
Elapsed time to handle libmount:x64-linux: 772 us
libmount:x64-linux package ABI: 7dd1a41caeecd4d59d324b708cddc7b1afd91ae45efc3768c7f880f27b98637e
Installing 34/89 liblzma:x64-linux@5.8.1...
Elapsed time to handle liblzma:x64-linux: 30.6 ms
liblzma:x64-linux package ABI: 1030a13bcdbd853153fa32af93800149cdcb1ac29b9c25f25f0ce3887cdcde5b
Installing 35/89 libcap:x64-linux@2.73#1...
Elapsed time to handle libcap:x64-linux: 911 us
libcap:x64-linux package ABI: 2c840088b3f47a7bc6d42b7bc4f9cdaf805c5f22a84c5e9e9ffb4b2a5d80a6d7
Installing 36/89 libsystemd:x64-linux@257.8...
Elapsed time to handle libsystemd:x64-linux: 883 us
libsystemd:x64-linux package ABI: 245ef4e64d90d8e78e23a6a96e1a1f138c033d36b4918fc4c56eba18ef8db5e6
Installing 37/89 dbus[core,systemd]:x64-linux@1.16.2#2...
Elapsed time to handle dbus:x64-linux: 1.79 ms
dbus:x64-linux package ABI: 3aec6aa6ce6be2132d93c978a22a12c8ad0b70c85b74b57084683ddebad366f8
Installing 38/89 libffi:x64-linux@3.5.2...
Elapsed time to handle libffi:x64-linux: 909 us
libffi:x64-linux package ABI: ceb11998089688f65a1f9526b150ca95b5097df18dbfff9e7b0c176db20f65b2
Installing 39/89 gettext-libintl:x64-linux@0.22.5#4...
Elapsed time to handle gettext-libintl:x64-linux: 689 us
gettext-libintl:x64-linux package ABI: 904fc0711503b34b9a500aeea08c89495597c2edd94fd14624d4d5a09cc645df
Installing 40/89 gettext[core,tools]:x64-linux@0.22.5#3...
Elapsed time to handle gettext:x64-linux: 3.57 ms
gettext:x64-linux package ABI: 58829136fafc07d9b82ceb46bf4b952ac04d482076053f912ebfc9e9ece25b17
Installing 41/89 glib:x64-linux@2.84.2#2...
Elapsed time to handle glib:x64-linux: 8.64 ms
glib:x64-linux package ABI: e03285bd2f2707e6c716e2f26bb125dff76acf00a00f9324f3a214a28139d841
Installing 42/89 at-spi2-core:x64-linux@2.44.1#3...
Elapsed time to handle at-spi2-core:x64-linux: 1.84 ms
at-spi2-core:x64-linux package ABI: 7f1d261fb60bf9b52f360efb0382068d511bf0b07534545798a8aa258ba0ffca
Installing 43/89 qt5-base[core,openssl,sqlite3plugin]:x64-linux@5.15.17#2...
Elapsed time to handle qt5-base:x64-linux: 42.9 ms
qt5-base:x64-linux package ABI: 9bb3dc1c892c7295a5024374122e01894a6dbe8fc26d4a8fad32a444bec52b1b
Installing 44/89 qt5-svg:x64-linux@5.15.17...
Elapsed time to handle qt5-svg:x64-linux: 3.88 ms
qt5-svg:x64-linux package ABI: 0bfcd9a2940da4fce32172719bd15ff2cb4bcf3ceab20e87eeb23d1b31b6b890
Installing 45/89 libwebp[core,libwebpmux,nearlossless,simd]:x64-linux@1.6.0#1...
Elapsed time to handle libwebp:x64-linux: 3.8 ms
libwebp:x64-linux package ABI: a4ab4330f40ec65ad1d2d69356afa113eddc5e619eacc2842fdf6f07732b29a2
Installing 46/89 tiff[core,jpeg,lzma,zip]:x64-linux@4.7.1...
Elapsed time to handle tiff:x64-linux: 3.7 ms
tiff:x64-linux package ABI: 2354d361cd699bb27ec23b5cd39825a4034c6fa7af6c3501ef7cc43185d4ad73
Installing 47/89 qt5-imageformats[core,tiff,webp]:x64-linux@5.15.17...
Elapsed time to handle qt5-imageformats:x64-linux: 3.52 ms
qt5-imageformats:x64-linux package ABI: b5b5b0e005d58058ec42f661ac44ea2a7c7bfd4525ace2b271bbeae19f7d4434
Installing 48/89 qt5-declarative[core,platform-default-features]:x64-linux@5.15.17...
Elapsed time to handle qt5-declarative:x64-linux: 16.1 ms
qt5-declarative:x64-linux package ABI: 731bf0ee308e5a7d9066ff5fe9546f63bf7292e9537d8c4d38ff9576717de1fe
Installing 49/89 qt5-tools:x64-linux@5.15.17#1...
Elapsed time to handle qt5-tools:x64-linux: 7.98 ms
qt5-tools:x64-linux package ABI: 919db292e16bdaf730056df12a7594b190b1370e02710c6da03109c5602be9cc
Installing 50/89 linuxdeployqt[core,qt5]:x64-linux@10.1.5...
Elapsed time to handle linuxdeployqt:x64-linux: 4.88 ms
linuxdeployqt:x64-linux package ABI: b6cdb6e979547e35e6a078908b802776107dd2595b526c87e016ad4593119523
Installing 51/89 qt5-x11extras:x64-linux@5.15.17...
Elapsed time to handle qt5-x11extras:x64-linux: 5.31 ms
qt5-x11extras:x64-linux package ABI: dd29b8352a90dbdd4021cce5a3370e9344567380de94d164674bf8ce2abad9de
Installing 52/89 qxt[core,qt5]:x64-linux@7.0.0-git...
Elapsed time to handle qxt:x64-linux: 7.42 ms
qxt:x64-linux package ABI: 5669416049493baf7915c1d13af4eb45207da929f2624d5fb646c929fa267ab4
Installing 53/89 cmake-modules:x64-linux@1.0.0...
Elapsed time to handle cmake-modules:x64-linux: 5.02 ms
cmake-modules:x64-linux package ABI: 788ac8e835ef8e87349db05fc98ce7bbd9b508e9c8dc161d2c3f31b300eb8030
Installing 54/89 vcpkg-boost:x64-linux@2025-03-29...
Elapsed time to handle vcpkg-boost:x64-linux: 4.52 ms
vcpkg-boost:x64-linux package ABI: 69734e5f9952a9d0aa315a37135c81a54962e0b040645751b8ff6f6880d42da7
Installing 55/89 boost-uninstall:x64-linux@1.88.0...
Elapsed time to handle boost-uninstall:x64-linux: 4.65 ms
boost-uninstall:x64-linux package ABI: 5b4127c614e42e522ccb7c0a9924f99f99a4ac360dee7db18e38ddb2b84e6182
Installing 56/89 boost-cmake:x64-linux@1.88.0...
Elapsed time to handle boost-cmake:x64-linux: 4.75 ms
boost-cmake:x64-linux package ABI: b1b624700589cb81399c789dd448532f8c0d303b5b45e98498ba24222ee774bf
Installing 57/89 boost-headers:x64-linux@1.88.0...
Elapsed time to handle boost-headers:x64-linux: 4.85 ms
boost-headers:x64-linux package ABI: 54e1d2ae9c2019edd6256eb9c39a3a84faee4f110f562ac33ef24a75299079ea
Installing 58/89 boost-config:x64-linux@1.88.0...
Elapsed time to handle boost-config:x64-linux: 6.87 ms
boost-config:x64-linux package ABI: f64383132b6f2955915c57810fc129ffd22aab613d5fe2dc117cec40c889ade1
Installing 59/89 boost-static-assert:x64-linux@1.88.0...
Elapsed time to handle boost-static-assert:x64-linux: 4.67 ms
boost-static-assert:x64-linux package ABI: 29e7aaad49767bf955660210bde367cae605eabf7fd591836abe2b7b05f3a1af
Installing 60/89 boost-type-traits:x64-linux@1.88.0...
Elapsed time to handle boost-type-traits:x64-linux: 13.3 ms
boost-type-traits:x64-linux package ABI: ba8628970385d2b2e0c1ee1593d25aefa39340cba9a6cd9bc10986b37d47ad95
Installing 61/89 boost-assert:x64-linux@1.88.0...
Elapsed time to handle boost-assert:x64-linux: 5.05 ms
boost-assert:x64-linux package ABI: 1947a81c647839fd209976ec284abc0aa41c729830c617b342e0668fa043f7a9
Installing 62/89 boost-throw-exception:x64-linux@1.88.0...
Elapsed time to handle boost-throw-exception:x64-linux: 4.94 ms
boost-throw-exception:x64-linux package ABI: a04edc3f9ceb2d21bbefa3a2c3ce90049e1441a59d0000be6ee5aebe62379062
Installing 63/89 boost-preprocessor:x64-linux@1.88.0...
Elapsed time to handle boost-preprocessor:x64-linux: 11.7 ms
boost-preprocessor:x64-linux package ABI: 2767a3e289e43e052b45d2d5f52bceecd73f328f9ec23894bb1cb90f782a7be3
Installing 64/89 boost-io:x64-linux@1.88.0...
Elapsed time to handle boost-io:x64-linux: 5.33 ms
boost-io:x64-linux package ABI: c4af17ccd912eb9b06408c363fd59c5379dbf895589a65627d5a1a461e92e68e
Installing 65/89 boost-core:x64-linux@1.88.0...
Elapsed time to handle boost-core:x64-linux: 5.72 ms
boost-core:x64-linux package ABI: f24d676212eab901724798bd6f6fe8775b72d79aa7d0b050171d6bc52fea4696
Installing 66/89 boost-utility:x64-linux@1.88.0...
Elapsed time to handle boost-utility:x64-linux: 5.59 ms
boost-utility:x64-linux package ABI: 4ff23a6e55e353988586a6bca7f6d8dd44f51400ff77b5a73db15252bd2ddc30
Installing 67/89 boost-tuple:x64-linux@1.88.0...
Elapsed time to handle boost-tuple:x64-linux: 5.18 ms
boost-tuple:x64-linux package ABI: 33b1e1630455663cceb2ee8ed4c6bf895d4a6fa7f063915fba39404edac090ce
Installing 68/89 boost-smart-ptr:x64-linux@1.88.0...
Elapsed time to handle boost-smart-ptr:x64-linux: 6.01 ms
boost-smart-ptr:x64-linux package ABI: d7547a67cf1630491f1333a38686c779331a5529ec73055e6aa93b797cefd51e
Installing 69/89 boost-predef:x64-linux@1.88.0...
Elapsed time to handle boost-predef:x64-linux: 8.83 ms
boost-predef:x64-linux package ABI: 84424f75fa930db414c958d74d096f2c006272ed1c935d0f49949b3be8ee9713
Installing 70/89 boost-mpl:x64-linux@1.88.0...
Elapsed time to handle boost-mpl:x64-linux: 13.6 ms
boost-mpl:x64-linux package ABI: ce01e30cecc0acc3e3a0875e502700f3eccec26bca0507d415459f3f2d1837e8
Installing 71/89 boost-move:x64-linux@1.88.0...
Elapsed time to handle boost-move:x64-linux: 10.5 ms
boost-move:x64-linux package ABI: dfc9def42b2d61ad2d6a44314a92b0f444ff34e0373b0ba6526055d86b6f511c
Installing 72/89 boost-optional:x64-linux@1.88.0...
Elapsed time to handle boost-optional:x64-linux: 6.02 ms
boost-optional:x64-linux package ABI: be70b7a55bdd67438dc0773b8fa460cbe7e63a32d8f11ac616140a6f03814b14
Installing 73/89 boost-mp11:x64-linux@1.88.0...
Elapsed time to handle boost-mp11:x64-linux: 6.09 ms
boost-mp11:x64-linux package ABI: 9124e005ce33fc085f5ccfa4519b79abb7725044e1acd721928072794372b1b4
Installing 74/89 boost-typeof:x64-linux@1.88.0...
Elapsed time to handle boost-typeof:x64-linux: 8.33 ms
boost-typeof:x64-linux package ABI: 8fb2344f6597b944c85e926f4701aa2a9da966bafe18fa215e04bed6dc5e52fe
Installing 75/89 boost-detail:x64-linux@1.88.0...
Elapsed time to handle boost-detail:x64-linux: 5.96 ms
boost-detail:x64-linux package ABI: dfbb34ad12259dbd980aeb335ddcc852f6ad840068368b12699788dfd4a1453b
Installing 76/89 boost-function-types:x64-linux@1.88.0...
Elapsed time to handle boost-function-types:x64-linux: 6.85 ms
boost-function-types:x64-linux package ABI: 5b364ef596ab6fc3fd3f88c41f1258e256f7affa628ae3b5036f77ad986c8863
Installing 77/89 boost-bind:x64-linux@1.88.0...
Elapsed time to handle boost-bind:x64-linux: 6.25 ms
boost-bind:x64-linux package ABI: f90207c76b268ec1fa5d6524dbeeedd651e4ae175fcbd737b482f924da5a0f00
Installing 78/89 boost-function:x64-linux@1.88.0...
Elapsed time to handle boost-function:x64-linux: 6.36 ms
boost-function:x64-linux package ABI: 4426b1a004de306517a06fbdc138ca7d056c2a798169cb7e80d51e7455f36bc2
Installing 79/89 boost-functional:x64-linux@1.88.0...
Elapsed time to handle boost-functional:x64-linux: 6.96 ms
boost-functional:x64-linux package ABI: f2e4728b1e1e5bade8444675dd9dcd021ccbdf578c6a33d6d0e0101018844651
Installing 80/89 boost-describe:x64-linux@1.88.0...
Elapsed time to handle boost-describe:x64-linux: 6.15 ms
boost-describe:x64-linux package ABI: 981ae66671f917d6fcdcccdf8d9958f005b48522f59909fa069b6acac833acde
Installing 81/89 boost-container-hash:x64-linux@1.88.0...
Elapsed time to handle boost-container-hash:x64-linux: 9.95 ms
boost-container-hash:x64-linux package ABI: c5b9464bf20612c378f84a5d8ca032acee30f2df9d77296efdf0045f2e5c40b0
Installing 82/89 boost-fusion:x64-linux@1.88.0...
Elapsed time to handle boost-fusion:x64-linux: 15.9 ms
boost-fusion:x64-linux package ABI: 253811d1afe1089982b0b59b6834760f022f56fd43518193847b31d7fb4228eb
Installing 83/89 boost-concept-check:x64-linux@1.88.0...
Elapsed time to handle boost-concept-check:x64-linux: 7.12 ms
boost-concept-check:x64-linux package ABI: 20368eae5f7e6f8ac534c7050ad50b810efbe234fd1613b0a2ad5a6316d5a465
Installing 84/89 boost-iterator:x64-linux@1.88.0...
Elapsed time to handle boost-iterator:x64-linux: 7.55 ms
boost-iterator:x64-linux package ABI: 4761eda3117ff7e6cf89fa64ceb67b2734efb1bf42b247373763122700f0aeb3
Installing 85/89 boost-integer:x64-linux@1.88.0...
Elapsed time to handle boost-integer:x64-linux: 7.05 ms
boost-integer:x64-linux package ABI: 88228f9f7c158b59c40003ad57055714eac9b4a7ffbab5932e4f917790dd60a5
Installing 86/89 boost-multi-index:x64-linux@1.88.0...
Elapsed time to handle boost-multi-index:x64-linux: 7.38 ms
boost-multi-index:x64-linux package ABI: b376f24361a71a919b86ad93c81b9d5be7edde38b0f8b839a8fa1dbc943936b2
Installing 87/89 boost-lambda:x64-linux@1.88.0...
Elapsed time to handle boost-lambda:x64-linux: 7.19 ms
boost-lambda:x64-linux package ABI: f8b0dddd41902069a58430ce25d743a69a049f4ed136114433bb859a43c0ccfe
Installing 88/89 boost-bimap:x64-linux@1.88.0...
Elapsed time to handle boost-bimap:x64-linux: 11.4 ms
boost-bimap:x64-linux package ABI: 7dd24d47c75c6242a1399573357f677d6d10bd7e0b04ca59782f7d2c2ce55851
Installing 89/89 qt-basic-utils[core,qt5]:x64-linux@3.0.0-git...
Elapsed time to handle qt-basic-utils:x64-linux: 9.39 ms
qt-basic-utils:x64-linux package ABI: 11f66b5862352bd3d5447de2bd863e74a18563057ec9c480afe036fa4aaebcee
Installed contents are licensed to you by owners. Microsoft is not responsible for, nor does it grant any licenses to, third-party packages.
Some packages did not declare an SPDX license. Check the `copyright` file for each package for more information about their licensing.
Packages installed in this vcpkg installation declare the following licenses:
(AFL-2.1 OR GPL-2.0-or-later)
(BSD-3-Clause OR GPL-2.0-only)
(FTL OR GPL-2.0-or-later)
Apache-2.0
BSD-2-Clause
BSD-3-Clause
BSL-1.0
GPL-3.0-only
GPL-3.0-or-later
LGPL-2.1-or-later
LGPL-3.0-or-later
MIT
MIT-Modern-Variant
Zlib
blessing
bzip2-1.0.6
libpng-2.0
libtiff
qt5-base provides pkg-config modules:

  # Qt Concurrent module
  Qt5Concurrent

  # Qt Core module
  Qt5Core

  # Qt DBus module
  Qt5DBus

  # Qt Gui module
  Qt5Gui

  # Qt Network module
  Qt5Network

  # Qt OpenGL module
  Qt5OpenGL

  # Qt OpenGLExtensions module
  Qt5OpenGLExtensions

  # Qt PrintSupport module
  Qt5PrintSupport

  # Qt Sql module
  Qt5Sql

  # Qt Unit Testing Library
  Qt5Test

  # Qt Widgets module
  Qt5Widgets

  # Qt Xml module
  Qt5Xml

qt5-tools provides pkg-config modules:

  # Qt Designer module
  Qt5Designer

  # Qt Help module
  Qt5Help

  # Qt UiPlugin module
  Qt5UiPlugin

  # Qt UiTools module
  Qt5UiTools

qt-basic-utils provides CMake targets:

  # this is heuristically generated, and may not be correct
  find_package(QtBasicUtils CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qbu::qbuLog Qbu::qbuBase Qbu::qbuCmdLine Qbu::qbuDataBase)

All requested installations completed successfully in: 445 ms
-- Running vcpkg install - done
-- The C compiler identification is GNU 14.2.0
-- The CXX compiler identification is GNU 14.2.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- QT_VERSION_MAJOR=5
testQtBasicUtils_QT_VERSION=5
-- Found X11: /usr/lib/x86_64-linux-gnu/libX11.so;/usr/lib/x86_64-linux-gnu/libXext.so - /usr/include
-- Looking for module: Qt5::Core Qt5Core in
-- Looking for module: Qt5::Widgets Qt5Widgets in
-- Looking for module: Qt5::Xml Qt5Xml in
-- Looking for module: Qt5::X11Extras Qt5X11Extras in
-- Processing: /home/john/code/testQtBasicUtils/Utilities/Testing/CMakeLists.txt
-- QXT_LIBRARIES= Qxt::QxtCore,Qxt::QxtGui
--
 Properties for TARGET Qxt::QxtCore:
   Qxt::QxtCore.INTERFACE_INCLUDE_DIRECTORIES = "/home/john/code/testQtBasicUtils/build/vcpkg_installed/x64-linux/include/QxtCore;/home/john/code/testQtBasicUtils/build/vcpkg_installed/x64-linux/include"
   Qxt::QxtCore.INTERFACE_LINK_LIBRARIES = "Qt5::Core;Qt5::Gui;Qt5::X11Extras"
   Qxt::QxtCore.LINK_LIBRARIES = <NOTFOUND>
   Qxt::QxtCore.INTERFACE_COMPILE_DEFINITIONS = <NOTFOUND>
   Qxt::QxtCore.LOCATION = "/home/john/code/testQtBasicUtils/build/vcpkg_installed/x64-linux/debug/lib/libQxtCored.so"
 Properties for TARGET Qxt::QxtGui:
   Qxt::QxtGui.INTERFACE_INCLUDE_DIRECTORIES = "/home/john/code/testQtBasicUtils/build/vcpkg_installed/x64-linux/include/QxtGui;/home/john/code/testQtBasicUtils/build/vcpkg_installed/x64-linux/include"
   Qxt::QxtGui.INTERFACE_LINK_LIBRARIES = "Qt5::Core;Qt5::Gui;Qt5::Widgets;Qxt::QxtCore"
   Qxt::QxtGui.LINK_LIBRARIES = <NOTFOUND>
   Qxt::QxtGui.INTERFACE_COMPILE_DEFINITIONS = <NOTFOUND>
   Qxt::QxtGui.LOCATION = "/home/john/code/testQtBasicUtils/build/vcpkg_installed/x64-linux/debug/lib/libQxtGuid.so"

-- add_definitions(-DQBU_BUILD_DATABASE)
-- Configuring done (12.8s)
-- Generating done (0.0s)
-- Build files have been written to: /home/john/code/testQtBasicUtils/build
john@ubuntu01:~/code/testQtBasicUtils/build$
```
After you have cmake configure it will use the preset you selected and that will setup the CMAKE_TOOLCHAIN for vcpkg witch will have vcpkg install the dependencies listed in the vcpkg.json file in the root folder of the project. Since vcpkg caches the installed binaries many of the dependencies didn't need to be built this time so the install of the dependencies was fast.

## Now build the project:
```bash
john@ubuntu01:~/code/testQtBasicUtils/build$ cmake --build .
[10/12] Building CXX object Utilities/Testing/CMakeFiles/BasicTest.dir/src/testxml.cxx.o
/home/john/code/testQtBasicUtils/Utilities/Testing/src/testxml.cxx: In function 'bool test9()':
/home/john/code/testQtBasicUtils/Utilities/Testing/src/testxml.cxx:358:25: warning: 'QXmlInputSource' is deprecated [-Wdeprecated-declarations]
  358 |         QXmlInputSource source;
      |                         ^~~~~~
In file included from /home/john/code/testQtBasicUtils/Utilities/Testing/src/testxml.cxx:9:
/home/john/code/testQtBasicUtils/build/vcpkg_installed/x64-linux/include/qt5/QtXml/qxml.h:197:49: note: declared here
  197 | class QT_DEPRECATED_VERSION(5, 15) Q_XML_EXPORT QXmlInputSource
      |                                                 ^~~~~~~~~~~~~~~
/home/john/code/testQtBasicUtils/Utilities/Testing/src/testxml.cxx:360:26: warning: 'QXmlSimpleReader' is deprecated: Use QXmlStreamReader [-Wdeprecated-declarations]
  360 |         QXmlSimpleReader reader;
      |                          ^~~~~~
/home/john/code/testQtBasicUtils/build/vcpkg_installed/x64-linux/include/qt5/QtXml/qxml.h:275:75: note: declared here
  275 | class QT_DEPRECATED_VERSION_X(5, 15, "Use QXmlStreamReader") Q_XML_EXPORT QXmlSimpleReader
      |                                                                           ^~~~~~~~~~~~~~~~
/home/john/code/testQtBasicUtils/Utilities/Testing/src/testxml.cxx:361:23: warning: 'bool QDomDocument::setContent(QXmlInputSource*, QXmlReader*, QString*, int*, int*)' is deprecated: Use other overloads instead [-Wdeprecated-declarations]
  361 |         doc.setContent(&source, &reader);
      |         ~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~
In file included from /home/john/code/testQtBasicUtils/build/vcpkg_installed/x64-linux/include/qt5/QtXml/QDomDocument:1,
                 from /home/john/code/vcpkg/buildtrees/qt-basic-utils/src/c1e1b2d14f-f45b606379.clean/Libraries/src/qbuLog/qbuLogPCH.h:6,
                 from /home/john/code/testQtBasicUtils/build/Utilities/Testing/CMakeFiles/BasicTest.dir/cmake_pch.hxx:5,
                 from <command-line>:
/home/john/code/testQtBasicUtils/build/vcpkg_installed/x64-linux/include/qt5/QtXml/qdom.h:356:10: note: declared here
  356 |     bool setContent(QXmlInputSource *source, QXmlReader *reader, QString *errorMsg=nullptr, int *errorLine=nullptr, int *errorColumn=nullptr );
      |          ^~~~~~~~~~
[12/12] Linking CXX executable bin/BasicTest
john@ubuntu01:~/code/testQtBasicUtils/build$
```

## Now run the unit tests:
```bash
john@ubuntu01:~/code/testQtBasicUtils/build$ cmake --build . --target test
[0/1] Running tests...
Test project /home/john/code/testQtBasicUtils/build
      Start  1: DBSingleQuote0
 1/98 Test  #1: DBSingleQuote0 ...................   Passed    0.07 sec
      Start  2: DBSingleQuote0_WF
 2/98 Test  #2: DBSingleQuote0_WF ................   Passed    0.05 sec
      Start  3: DBSingleQuote1
 3/98 Test  #3: DBSingleQuote1 ...................   Passed    0.05 sec
      Start  4: DBSingleQuote1_WF
 4/98 Test  #4: DBSingleQuote1_WF ................   Passed    0.05 sec
      Start  5: DBSingleQuote2
 5/98 Test  #5: DBSingleQuote2 ...................   Passed    0.05 sec
      Start  6: DBSingleQuote2_WF
 6/98 Test  #6: DBSingleQuote2_WF ................   Passed    0.05 sec
      Start  7: DBSingleQuote3
 7/98 Test  #7: DBSingleQuote3 ...................   Passed    0.05 sec
      Start  8: DBSingleQuote3_WF
 8/98 Test  #8: DBSingleQuote3_WF ................   Passed    0.05 sec
      Start  9: DBSingleQuote4
 9/98 Test  #9: DBSingleQuote4 ...................   Passed    0.05 sec
      Start 10: DBSingleQuote4_WF
10/98 Test #10: DBSingleQuote4_WF ................   Passed    0.05 sec
      Start 11: DBSingleQuote5
11/98 Test #11: DBSingleQuote5 ...................   Passed    0.05 sec
      Start 12: DBSingleQuote5_WF
12/98 Test #12: DBSingleQuote5_WF ................   Passed    0.05 sec
      Start 13: DBSingleQuote6
13/98 Test #13: DBSingleQuote6 ...................   Passed    0.05 sec
      Start 14: DBSingleQuote6_WF
14/98 Test #14: DBSingleQuote6_WF ................   Passed    0.05 sec
      Start 15: DBSingleQuote7
15/98 Test #15: DBSingleQuote7 ...................   Passed    0.05 sec
      Start 16: DBSingleQuote7_WF
16/98 Test #16: DBSingleQuote7_WF ................   Passed    0.05 sec
      Start 17: DBSingleQuote8
17/98 Test #17: DBSingleQuote8 ...................   Passed    0.05 sec
      Start 18: DBSingleQuote8_WF
18/98 Test #18: DBSingleQuote8_WF ................   Passed    0.05 sec
      Start 19: DBSingleQuote9
19/98 Test #19: DBSingleQuote9 ...................   Passed    0.05 sec
      Start 20: DBSingleQuote9_WF
20/98 Test #20: DBSingleQuote9_WF ................   Passed    0.05 sec
      Start 21: DBSingleQuote10
21/98 Test #21: DBSingleQuote10 ..................   Passed    0.05 sec
      Start 22: DBSingleQuote11
22/98 Test #22: DBSingleQuote11 ..................   Passed    0.05 sec
      Start 23: DBSingleQuote12
23/98 Test #23: DBSingleQuote12 ..................   Passed    0.07 sec
      Start 24: DBSingleQuote13
24/98 Test #24: DBSingleQuote13 ..................   Passed    0.05 sec
      Start 25: DBSingleQuote14
25/98 Test #25: DBSingleQuote14 ..................   Passed    0.05 sec
      Start 26: DBSingleQuote15
26/98 Test #26: DBSingleQuote15 ..................   Passed    0.05 sec
      Start 27: DBSingleQuote16
27/98 Test #27: DBSingleQuote16 ..................   Passed    0.05 sec
      Start 28: DBSingleQuote17
28/98 Test #28: DBSingleQuote17 ..................   Passed    0.05 sec
      Start 29: DBSingleQuote18
29/98 Test #29: DBSingleQuote18 ..................   Passed    0.06 sec
      Start 30: DBSingleQuote19
30/98 Test #30: DBSingleQuote19 ..................   Passed    0.11 sec
      Start 31: StringOpts0
31/98 Test #31: StringOpts0 ......................   Passed    0.06 sec
      Start 32: StringOpts1
32/98 Test #32: StringOpts1 ......................   Passed    0.06 sec
      Start 33: StringOpts2
33/98 Test #33: StringOpts2 ......................   Passed    0.06 sec
      Start 34: StringOpts3
34/98 Test #34: StringOpts3 ......................   Passed    0.05 sec
      Start 35: SetVariable0
35/98 Test #35: SetVariable0 .....................   Passed    0.05 sec
      Start 36: SetVariable1
36/98 Test #36: SetVariable1 .....................   Passed    0.06 sec
      Start 37: InvalidOpt0
37/98 Test #37: InvalidOpt0 ......................   Passed    0.06 sec
      Start 38: InvalidOpt1
38/98 Test #38: InvalidOpt1 ......................   Passed    0.03 sec
      Start 39: InvalidOpt2
39/98 Test #39: InvalidOpt2 ......................   Passed    0.05 sec
      Start 40: Test0
40/98 Test #40: Test0 ............................   Passed    0.06 sec
      Start 41: Test1
41/98 Test #41: Test1 ............................   Passed    0.06 sec
      Start 42: StringListArg0
42/98 Test #42: StringListArg0 ...................   Passed    0.06 sec
      Start 43: StringListArg1
43/98 Test #43: StringListArg1 ...................   Passed    0.06 sec
      Start 44: StringListOpt0
44/98 Test #44: StringListOpt0 ...................   Passed    0.06 sec
      Start 45: StringListOpt1
45/98 Test #45: StringListOpt1 ...................   Passed    0.06 sec
      Start 46: PropMap0
46/98 Test #46: PropMap0 .........................   Passed    0.05 sec
      Start 47: PropMap1
47/98 Test #47: PropMap1 .........................   Passed    0.07 sec
      Start 48: BoolOpt1
48/98 Test #48: BoolOpt1 .........................   Passed    0.07 sec
      Start 49: BoolOpt2
49/98 Test #49: BoolOpt2 .........................   Passed    0.06 sec
      Start 50: ExtBoolOpt1
50/98 Test #50: ExtBoolOpt1 ......................   Passed    0.06 sec
      Start 51: ExtBoolOpt2
51/98 Test #51: ExtBoolOpt2 ......................   Passed    0.06 sec
      Start 52: ExtBoolOpt3
52/98 Test #52: ExtBoolOpt3 ......................   Passed    0.06 sec
      Start 53: ExtBoolOpt4
53/98 Test #53: ExtBoolOpt4 ......................   Passed    0.06 sec
      Start 54: ExtBoolOpt5
54/98 Test #54: ExtBoolOpt5 ......................   Passed    0.06 sec
      Start 55: FloatArgs0
55/98 Test #55: FloatArgs0 .......................   Passed    0.06 sec
      Start 56: FloatArgs1
56/98 Test #56: FloatArgs1 .......................   Passed    0.06 sec
      Start 57: FloatArgs2
57/98 Test #57: FloatArgs2 .......................   Passed    0.06 sec
      Start 58: FloatArgs3
58/98 Test #58: FloatArgs3 .......................   Passed    0.03 sec
      Start 59: FloatArgs4
59/98 Test #59: FloatArgs4 .......................   Passed    0.05 sec
      Start 60: FloatArgs5
60/98 Test #60: FloatArgs5 .......................   Passed    0.05 sec
      Start 61: FloatArgs6
61/98 Test #61: FloatArgs6 .......................   Passed    0.06 sec
      Start 62: FloatArgs7
62/98 Test #62: FloatArgs7 .......................   Passed    0.06 sec
      Start 63: FloatArgs8
63/98 Test #63: FloatArgs8 .......................   Passed    0.03 sec
      Start 64: DoubleArgs0
64/98 Test #64: DoubleArgs0 ......................   Passed    0.08 sec
      Start 65: DoubleArgs1
65/98 Test #65: DoubleArgs1 ......................   Passed    0.07 sec
      Start 66: DoubleArgs2
66/98 Test #66: DoubleArgs2 ......................   Passed    0.06 sec
      Start 67: DoubleArgs3
67/98 Test #67: DoubleArgs3 ......................   Passed    0.03 sec
      Start 68: DoubleArgs4
68/98 Test #68: DoubleArgs4 ......................   Passed    0.05 sec
      Start 69: DoubleArgs5
69/98 Test #69: DoubleArgs5 ......................   Passed    0.05 sec
      Start 70: DoubleArgs6
70/98 Test #70: DoubleArgs6 ......................   Passed    0.06 sec
      Start 71: DoubleArgs7
71/98 Test #71: DoubleArgs7 ......................   Passed    0.06 sec
      Start 72: DoubleArgs8
72/98 Test #72: DoubleArgs8 ......................   Passed    0.06 sec
      Start 73: XMLExport0
73/98 Test #73: XMLExport0 .......................   Passed    0.06 sec
      Start 74: XMLExport1
74/98 Test #74: XMLExport1 .......................   Passed    0.06 sec
      Start 75: XMLExport2
75/98 Test #75: XMLExport2 .......................   Passed    0.06 sec
      Start 76: XMLExport3
76/98 Test #76: XMLExport3 .......................   Passed    0.05 sec
      Start 77: XMLExport4
77/98 Test #77: XMLExport4 .......................   Passed    0.06 sec
      Start 78: XMLExport5
78/98 Test #78: XMLExport5 .......................   Passed    0.06 sec
      Start 79: XMLExport6
79/98 Test #79: XMLExport6 .......................   Passed    0.05 sec
      Start 80: XMLExport7
80/98 Test #80: XMLExport7 .......................   Passed    0.06 sec
      Start 81: XMLExport8
81/98 Test #81: XMLExport8 .......................   Passed    0.06 sec
      Start 82: XMLExport9
82/98 Test #82: XMLExport9 .......................   Passed    0.06 sec
      Start 83: XMLExport10
83/98 Test #83: XMLExport10 ......................   Passed    0.06 sec
      Start 84: XMLExport11
84/98 Test #84: XMLExport11 ......................   Passed    0.06 sec
      Start 85: XMLImport0
85/98 Test #85: XMLImport0 .......................   Passed    0.06 sec
      Start 86: XMLPerformance0
86/98 Test #86: XMLPerformance0 ..................   Passed    5.03 sec
      Start 87: UserProp0
87/98 Test #87: UserProp0 ........................   Passed    0.05 sec
      Start 88: UserProp1
88/98 Test #88: UserProp1 ........................   Passed    0.06 sec
      Start 89: UserProp2
89/98 Test #89: UserProp2 ........................   Passed    0.06 sec
      Start 90: UserProp3
90/98 Test #90: UserProp3 ........................   Passed    0.06 sec
      Start 91: UserProp4
91/98 Test #91: UserProp4 ........................   Passed    0.06 sec
      Start 92: UserProp5
92/98 Test #92: UserProp5 ........................   Passed    0.06 sec
      Start 93: UserProp6
93/98 Test #93: UserProp6 ........................   Passed    0.03 sec
      Start 94: UserProp7
94/98 Test #94: UserProp7 ........................   Passed    0.05 sec
      Start 95: UserProp8_PropMap_operator=
95/98 Test #95: UserProp8_PropMap_operator= ......   Passed    0.08 sec
      Start 96: UserProp9_PropList_operator=
96/98 Test #96: UserProp9_PropList_operator= .....   Passed    0.06 sec
      Start 97: UserProp10
97/98 Test #97: UserProp10 .......................   Passed    0.03 sec
      Start 98: UserProp11
98/98 Test #98: UserProp11 .......................   Passed    0.05 sec

100% tests passed, 0 tests failed out of 98

Total Test time (real) =  10.33 sec
john@ubuntu01:~/code/testQtBasicUtils/build$
```

**Note:** On MSVC the tests are in the **RUN_TESTS** target. On other systems its the **test** target.

