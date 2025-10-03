## Clone this repo.

```powershell
PS C:\Users\John\code> gh repo clone drescherjm/testQtBasicUtils
Cloning into 'testQtBasicUtils'...
remote: Enumerating objects: 140, done.
remote: Counting objects: 100% (140/140), done.
remote: Compressing objects: 100% (97/97), done.
remote: Total 140 (delta 55), reused 119 (delta 37), pack-reused 0 (from 0)
Receiving objects: 100% (140/140), 39.08 KiB | 1.86 MiB/s, done.
Resolving deltas: 100% (55/55), done.
PS C:\Users\John\code>
```

## Create the build folder.
```powershell
PS C:\Users\John\code> mkdir .\testQtBasicUtils\build


    Directory: C:\Users\John\code\testQtBasicUtils


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         10/2/2025   9:42 PM                build


PS C:\Users\John\code>
```

## Change directory to the build folder
```powershell
PS C:\Users\John\code> cd .\testQtBasicUtils\build
PS C:\Users\John\code\testQtBasicUtils\build>
```

## This project has a CMakePresets.json with several presets that can make the initial settings less work.

### We can see the list using the following:
```powershell
PS C:\Users\John\code\testQtBasicUtils\build> cmake -S .. --list-presets
Available configure presets:

  "qt5-vcpkg-ninja"
  "qt6-vcpkg-ninja"
  "qt5-vcpkg-vs2019"
  "qt6-vcpkg-vs2019"
  "qt5-vcpkg-vs2022"
  "qt6-vcpkg-vs2022"
```

For this demo we are on MS Windows with Visual Studio 2022 installed so ***qt6-vcpkg-vs2022*** is a good choice.

## Configure with cmake using the presets.

```powershell
PS C:\Users\John\code\testQtBasicUtils\build> cmake -S .. --preset qt6-vcpkg-vs2022
-- Current=Qt6 Last=
-- Running vcpkg install
Detecting compiler hash for triplet x64-windows...
Compiler found: C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.44.35207/bin/Hostx64/x64/cl.exe
The following packages will be built and installed:
  * boost-assert:x64-windows@1.88.0
  * boost-bimap:x64-windows@1.88.0
  * boost-bind:x64-windows@1.88.0
  * boost-cmake:x64-windows@1.88.0
  * boost-concept-check:x64-windows@1.88.0
  * boost-config:x64-windows@1.88.0
  * boost-container-hash:x64-windows@1.88.0
  * boost-core:x64-windows@1.88.0
  * boost-describe:x64-windows@1.88.0
  * boost-detail:x64-windows@1.88.0
  * boost-function:x64-windows@1.88.0
  * boost-function-types:x64-windows@1.88.0
  * boost-functional:x64-windows@1.88.0
  * boost-fusion:x64-windows@1.88.0
  * boost-headers:x64-windows@1.88.0
  * boost-integer:x64-windows@1.88.0
  * boost-io:x64-windows@1.88.0
  * boost-iterator:x64-windows@1.88.0
  * boost-lambda:x64-windows@1.88.0
  * boost-move:x64-windows@1.88.0
  * boost-mp11:x64-windows@1.88.0
  * boost-mpl:x64-windows@1.88.0
  * boost-multi-index:x64-windows@1.88.0
  * boost-optional:x64-windows@1.88.0
  * boost-predef:x64-windows@1.88.0
  * boost-preprocessor:x64-windows@1.88.0
  * boost-smart-ptr:x64-windows@1.88.0
  * boost-static-assert:x64-windows@1.88.0
  * boost-throw-exception:x64-windows@1.88.0
  * boost-tuple:x64-windows@1.88.0
  * boost-type-traits:x64-windows@1.88.0
  * boost-typeof:x64-windows@1.88.0
  * boost-uninstall:x64-windows@1.88.0
  * boost-utility:x64-windows@1.88.0
  * brotli:x64-windows@1.1.0#1
  * bzip2[core,tool]:x64-windows@1.0.8#6
  * cmake-modules:x64-windows@1.0.0 -- C:\Users\John\code\testQtBasicUtils\vcpkg/ports\cmake-modules
  * dbus:x64-windows@1.16.2#2
  * double-conversion:x64-windows@3.3.1
  * egl-registry:x64-windows@2024-01-25
  * expat:x64-windows@2.7.2
  * freetype[brotli,bzip2,core,png,zlib]:x64-windows@2.13.3
  * harfbuzz[core,freetype]:x64-windows@11.3.3
  * icu[core,tools]:x64-windows@74.2#6
  * libjpeg-turbo:x64-windows@3.1.2
  * libpng:x64-windows@1.6.50
  * libpq[core,lz4,openssl,zlib]:x64-windows@16.9#1
  * lz4:x64-windows@1.10.0
  * opengl:x64-windows@2022-12-04#3
  * opengl-registry:x64-windows@2024-02-10#1
  * openssl:x64-windows@3.5.3
  * pcre2[core,jit,platform-default-features]:x64-windows@10.46
  * pkgconf:x64-windows@2.5.1#2
    qt-basic-utils[core,qt6]:x64-windows@3.0.0-git -- C:\Users\John\code\testQtBasicUtils\vcpkg/ports\qt-basic-utils
  * qt5compat[big-codecs,codecs,core,qml,textcodec]:x64-windows@6.9.1
    qtbase[brotli,concurrent,core,dbus,dnslookup,doubleconversion,freetype,gui,harfbuzz,icu,jpeg,network,opengl,openssl,pcre2,png,sql,sql-psql,sql-sqlite,testlib,thread,widgets,zstd]:x64-windows@6.9.1
  * qtdeclarative:x64-windows@6.9.1
  * qtlanguageserver:x64-windows@6.9.1
    qtscxml:x64-windows@6.9.1
  * qtshadertools:x64-windows@6.9.1
  * qtsvg:x64-windows@6.9.1
    qttools[core,designer,linguist]:x64-windows@6.9.1
    qxt[core,qt6]:x64-windows@7.0.0-git -- C:\Users\John\code\testQtBasicUtils\vcpkg/ports\qxt
  * sqlite3[core,json1]:x64-windows@3.50.4
  * vcpkg-boost:x64-windows@2025-03-29
  * vcpkg-cmake:x64-windows@2024-04-23
  * vcpkg-cmake-config:x64-windows@2024-05-23
  * vcpkg-cmake-get-vars:x64-windows@2025-05-29
  * vcpkg-make:x64-windows@2025-09-14
  * vcpkg-pkgconfig-get-modules:x64-windows@2024-04-03
  * vcpkg-tool-meson:x64-windows@1.9.0#1
  * zlib:x64-windows@1.3.1
  * zstd:x64-windows@1.5.7
Additional packages (*) will be modified to complete this operation.
Restored 73 package(s) from C:\Users\John\AppData\Local\vcpkg\archives in 45 s. Use --debug to see more details.
Installing 1/73 vcpkg-cmake-config:x64-windows@2024-05-23...
Elapsed time to handle vcpkg-cmake-config:x64-windows: 3.71 ms
vcpkg-cmake-config:x64-windows package ABI: 75b784218e3b0d6441d41afa382c545cc75dfbeb4b3e9083b84ad556bd8ccec3
Installing 2/73 vcpkg-cmake:x64-windows@2024-04-23...
Elapsed time to handle vcpkg-cmake:x64-windows: 9.72 ms
vcpkg-cmake:x64-windows package ABI: 81c17ae93216ab1b42e97be9539c1aa80aa44ea13b5a595e7789bdfb8ebfa532
Installing 3/73 zstd:x64-windows@1.5.7...
Elapsed time to handle zstd:x64-windows: 11.8 ms
zstd:x64-windows package ABI: b9440a84ecf4e2061dd5ffc315c6877c80110750049d5b3906c341d1cd73403b
Installing 4/73 sqlite3[core,json1]:x64-windows@3.50.4...
Elapsed time to handle sqlite3:x64-windows: 12 ms
sqlite3:x64-windows package ABI: 310ffe70fc04f15168ccef58256b7111d1bddaef11f4b6dd2aade62ea2b221ff
Installing 5/73 zlib:x64-windows@1.3.1...
Elapsed time to handle zlib:x64-windows: 10.7 ms
zlib:x64-windows package ABI: 99a282ecf83c57be363f22893b696e78539a9488c2e9310d9c53c0cde802d289
Installing 6/73 vcpkg-cmake-get-vars:x64-windows@2025-05-29...
Elapsed time to handle vcpkg-cmake-get-vars:x64-windows: 9.98 ms
vcpkg-cmake-get-vars:x64-windows package ABI: a6edb1c991d62905ec90872c7836bc98a2d9592733551492d586e557bfda3f0e
Installing 7/73 openssl:x64-windows@3.5.3...
Elapsed time to handle openssl:x64-windows: 42.2 ms
openssl:x64-windows package ABI: 78c3a0f3c02cb37148165d63d33d3f73b88c4638be6fc7bae514347edf3d46bc
Installing 8/73 lz4:x64-windows@1.10.0...
Elapsed time to handle lz4:x64-windows: 123 ms
lz4:x64-windows package ABI: b4acec74bd3747c1a13f9d1f3b83fe11920ce4182855e9815f80452041925153
Installing 9/73 vcpkg-tool-meson:x64-windows@1.9.0#1...
Elapsed time to handle vcpkg-tool-meson:x64-windows: 19 ms
vcpkg-tool-meson:x64-windows package ABI: 59b09e899adeffa3a93dad8a7b5e9cf1e31e41108f2728e79386f232e948f170
Installing 10/73 pkgconf:x64-windows@2.5.1#2...
Elapsed time to handle pkgconf:x64-windows: 18.9 ms
pkgconf:x64-windows package ABI: cfbc9105b816ed9e1f592dc3f0a86012b6ad5d96d23d6123cd992e11d049d910
Installing 11/73 vcpkg-pkgconfig-get-modules:x64-windows@2024-04-03...
Elapsed time to handle vcpkg-pkgconfig-get-modules:x64-windows: 14.1 ms
vcpkg-pkgconfig-get-modules:x64-windows package ABI: 7160015b064b5ab3b357ddc6822559f209dc318b80c4ac540e8d38dbdf1c8ca9
Installing 12/73 libpq[core,lz4,openssl,zlib]:x64-windows@16.9#1...
Elapsed time to handle libpq:x64-windows: 183 ms
libpq:x64-windows package ABI: fe4bdf5fa7ee080e59cf806c3e24c8698aedfdedaf307857d3bb2b462a78c954
Installing 13/73 libpng:x64-windows@1.6.50...
Elapsed time to handle libpng:x64-windows: 17.6 ms
libpng:x64-windows package ABI: e56cb8e1fe475cd33839680972a89aadd95f8dc415126bc78373232d2008ec78
Installing 14/73 pcre2[core,jit,platform-default-features]:x64-windows@10.46...
Elapsed time to handle pcre2:x64-windows: 39.4 ms
pcre2:x64-windows package ABI: d48c51213e1bbe41941a75076a54bdd8a4920fa36eae51756f82f967f42a3532
Installing 15/73 egl-registry:x64-windows@2024-01-25...
Elapsed time to handle egl-registry:x64-windows: 13.3 ms
egl-registry:x64-windows package ABI: 6689cb90739cd35465412420e1f98d7e640d68e13b983c6efa08ed16cff8a512
Installing 16/73 opengl-registry:x64-windows@2024-02-10#1...
Elapsed time to handle opengl-registry:x64-windows: 17.6 ms
opengl-registry:x64-windows package ABI: b32d3a63dd68149dad076512b1f4f44a8bac783368772198b3aefe31b9bbb5bf
Installing 17/73 opengl:x64-windows@2022-12-04#3...
Elapsed time to handle opengl:x64-windows: 13.1 ms
opengl:x64-windows package ABI: 2a1110d643091d2707026b87d84b252075ff7a27daaf9af40cfd0be2bd7ec591
Installing 18/73 libjpeg-turbo:x64-windows@3.1.2...
Elapsed time to handle libjpeg-turbo:x64-windows: 15.6 ms
libjpeg-turbo:x64-windows package ABI: 4923250b8626f87c8c7df15ad5e6baa41ca46e87842b8aa8f423ecff878146e1
Installing 19/73 vcpkg-make:x64-windows@2025-09-14...
Elapsed time to handle vcpkg-make:x64-windows: 14.4 ms
vcpkg-make:x64-windows package ABI: e4617cdfe1dcc25a4f0a24dfcebaed112f8a5a1f83cbf0cc91c95dd9c6c86e33
Installing 20/73 icu[core,tools]:x64-windows@74.2#6...
Elapsed time to handle icu:x64-windows: 56.5 ms
icu:x64-windows package ABI: 5c6bad9b0399a935ec9fffb62d808c08b39b43bb9a3ad72cdaae381680558b89
Installing 21/73 bzip2[core,tool]:x64-windows@1.0.8#6...
Elapsed time to handle bzip2:x64-windows: 18.6 ms
bzip2:x64-windows package ABI: c47e769bd1920b604ed91cb5b332bf935cea0a0543cb79ee04b0d500ebc4d59e
Installing 22/73 brotli:x64-windows@1.1.0#1...
Elapsed time to handle brotli:x64-windows: 19.9 ms
brotli:x64-windows package ABI: 8300ea33ae082fb32257702064fc048efe00ab3d1c6b66cd35878c6a68113918
Installing 23/73 freetype[brotli,bzip2,core,png,zlib]:x64-windows@2.13.3...
Elapsed time to handle freetype:x64-windows: 27.6 ms
freetype:x64-windows package ABI: 2d25ebf77b76e9a71cea530b201c681951e0b055437d204a54e6954ef7bbd7cf
Installing 24/73 harfbuzz[core,freetype]:x64-windows@11.3.3...
Elapsed time to handle harfbuzz:x64-windows: 24.7 ms
harfbuzz:x64-windows package ABI: db16c5c7f961cb3adf3f718bebf0cd4eb7f764af38e842e9a251b080a3f0d366
Installing 25/73 double-conversion:x64-windows@3.3.1...
Elapsed time to handle double-conversion:x64-windows: 17.6 ms
double-conversion:x64-windows package ABI: 98ba0a01ddd82a35e35e7d266e91c9396aa7fa6766a003ce73d87993d3ff92f9
Installing 26/73 expat:x64-windows@2.7.2...
Elapsed time to handle expat:x64-windows: 16.9 ms
expat:x64-windows package ABI: 4cc85a4bd8e88ea8e7a028583db19a76b4c90d8ef3281c8f3d701ac0de8b0745
Installing 27/73 dbus:x64-windows@1.16.2#2...
Elapsed time to handle dbus:x64-windows: 24.5 ms
dbus:x64-windows package ABI: f1e6272d48b6cac08484a0097ec0c0614d27a5a14708aeb1d9f8b7cfbca4cc69
Installing 28/73 qtbase[brotli,concurrent,core,dbus,dnslookup,doubleconversion,freetype,gui,harfbuzz,icu,jpeg,network,opengl,openssl,pcre2,png,sql,sql-psql,sql-sqlite,testlib,thread,widgets,zstd]:x64-windows@6.9.1...
Elapsed time to handle qtbase:x64-windows: 731 ms
qtbase:x64-windows package ABI: 8d2e000a9d7d7c11bae4846917348530d0389cf02e9071ff69b9b24f981117ab
Installing 29/73 qttools[core,designer,linguist]:x64-windows@6.9.1...
Elapsed time to handle qttools:x64-windows: 104 ms
qttools:x64-windows package ABI: 3b553aa8cbfe69e2dc02acde7aa50606057755c2f2a691d8e229ae44de6564a1
Installing 30/73 qtsvg:x64-windows@6.9.1...
Elapsed time to handle qtsvg:x64-windows: 47.4 ms
qtsvg:x64-windows package ABI: f5656f9f8d6f7cdbd4ca5b8e7f891828cd41051d2eca1fe16e18e62638b8320e
Installing 31/73 qtshadertools:x64-windows@6.9.1...
Elapsed time to handle qtshadertools:x64-windows: 37.2 ms
qtshadertools:x64-windows package ABI: c29806b5b52992164f91d79b76e281bd7ae43841a43b1ddcd92acc4fb479ec3c
Installing 32/73 qtlanguageserver:x64-windows@6.9.1...
Elapsed time to handle qtlanguageserver:x64-windows: 33.5 ms
qtlanguageserver:x64-windows package ABI: ca127cd606a1f1fcb5200026e161c49b4a7f1ccd49ed433929f468ca1d500412
Installing 33/73 qtdeclarative:x64-windows@6.9.1...
Elapsed time to handle qtdeclarative:x64-windows: 1.4 s
qtdeclarative:x64-windows package ABI: 6c82e27d19ed12039f3c6daf62d963e0cba155c97220558d50f096838af5cf6d
Installing 34/73 qt5compat[big-codecs,codecs,core,qml,textcodec]:x64-windows@6.9.1...
Elapsed time to handle qt5compat:x64-windows: 65.3 ms
qt5compat:x64-windows package ABI: 47e7e9b6939a37d6ea569cf8f153a2f89f1849db6e9f3fcad1321c67e2899ecb
Installing 35/73 qxt[core,qt6]:x64-windows@7.0.0-git...
Elapsed time to handle qxt:x64-windows: 94.5 ms
qxt:x64-windows package ABI: 4b6eeaad71d4d3368610f7e155700ac58e2a31009e893deecd1c14cb8a3aa115
Installing 36/73 qtscxml:x64-windows@6.9.1...
Elapsed time to handle qtscxml:x64-windows: 62.3 ms
qtscxml:x64-windows package ABI: e6b5d026d9f24ff9e28f3fbda1bfc3351eafce15a2d995c5524881e8e084ae5c
Installing 37/73 cmake-modules:x64-windows@1.0.0...
Elapsed time to handle cmake-modules:x64-windows: 34 ms
cmake-modules:x64-windows package ABI: 10c4b5378ac125f5ca6d1b15400d1005d8ff8607fb4c55052f62acc680f5c120
Installing 38/73 vcpkg-boost:x64-windows@2025-03-29...
Elapsed time to handle vcpkg-boost:x64-windows: 28.5 ms
vcpkg-boost:x64-windows package ABI: 02b3235a06e656c28cca95671fbe772cb05e54573cf3031a534081f44fc5349a
Installing 39/73 boost-uninstall:x64-windows@1.88.0...
Elapsed time to handle boost-uninstall:x64-windows: 27.6 ms
boost-uninstall:x64-windows package ABI: 98ebd25cb2786c9f7690bd45008d26c0697eed32eafa3ccbe3a49d648aa92f88
Installing 40/73 boost-cmake:x64-windows@1.88.0...
Elapsed time to handle boost-cmake:x64-windows: 29 ms
boost-cmake:x64-windows package ABI: 7e942c42d681b74f45b09357aba9ac90ba2c5e04a043348f5c707a3f4852da7f
Installing 41/73 boost-headers:x64-windows@1.88.0...
Elapsed time to handle boost-headers:x64-windows: 27.8 ms
boost-headers:x64-windows package ABI: 62125727eaf83aa7e2e022884c30cec2507e268f72c98493348ec1c28696b72d
Installing 42/73 boost-config:x64-windows@1.88.0...
Elapsed time to handle boost-config:x64-windows: 73.2 ms
boost-config:x64-windows package ABI: 28aace3fd96f4dd935f15f2bd0b4f7a7007fdc1cb32241da9b0896b3ebdfe602
Installing 43/73 boost-static-assert:x64-windows@1.88.0...
Elapsed time to handle boost-static-assert:x64-windows: 31 ms
boost-static-assert:x64-windows package ABI: 051446ffcdef6038d268af38925a01e267a48aee7dbff73f6ada7296efdaae51
Installing 44/73 boost-type-traits:x64-windows@1.88.0...
Elapsed time to handle boost-type-traits:x64-windows: 61.8 ms
boost-type-traits:x64-windows package ABI: e47fc45e13554fbdf795be491e57181cc06c74ac3a22ec8c0990fc6e28848336
Installing 45/73 boost-assert:x64-windows@1.88.0...
Elapsed time to handle boost-assert:x64-windows: 41.4 ms
boost-assert:x64-windows package ABI: eab9fefd6bfe6ecf06c833c37a3c136dd45114836ef2f12b6c0c0581261c511f
Installing 46/73 boost-throw-exception:x64-windows@1.88.0...
Elapsed time to handle boost-throw-exception:x64-windows: 39.7 ms
boost-throw-exception:x64-windows package ABI: 404c1f0cce5685e5b10d9693905366edcd05bdcacb48e0a475aa1968dd77ceba
Installing 47/73 boost-preprocessor:x64-windows@1.88.0...
Elapsed time to handle boost-preprocessor:x64-windows: 111 ms
boost-preprocessor:x64-windows package ABI: 7afa467aa8555541e2bdf6afee3921ce4c06149517c722c654a4b36e4d0c75f3
Installing 48/73 boost-io:x64-windows@1.88.0...
Elapsed time to handle boost-io:x64-windows: 32.2 ms
boost-io:x64-windows package ABI: aebec29f88a6224d525dac7bb404c602f8d3a6e5af250989192dc29aa4d33790
Installing 49/73 boost-core:x64-windows@1.88.0...
Elapsed time to handle boost-core:x64-windows: 43.1 ms
boost-core:x64-windows package ABI: 0555a6915647e2affb06d3fb9e30568e5f105bd90b0fcac1f1a789cfafdfec46
Installing 50/73 boost-utility:x64-windows@1.88.0...
Elapsed time to handle boost-utility:x64-windows: 35 ms
boost-utility:x64-windows package ABI: a7df5c7aa2942becced8c4ecce539489ef4192ad68bbb93e288f082ffa45b989
Installing 51/73 boost-tuple:x64-windows@1.88.0...
Elapsed time to handle boost-tuple:x64-windows: 31.2 ms
boost-tuple:x64-windows package ABI: 383466d18eee040a9983ae218022510411cdc75e4e92b859d9fff015ac950010
Installing 52/73 boost-smart-ptr:x64-windows@1.88.0...
Elapsed time to handle boost-smart-ptr:x64-windows: 45.9 ms
boost-smart-ptr:x64-windows package ABI: 066e052eea7f76c982ccd7bf31181e3c3cadce4654ef33479f41cec99bc149e5
Installing 53/73 boost-predef:x64-windows@1.88.0...
Elapsed time to handle boost-predef:x64-windows: 56.4 ms
boost-predef:x64-windows package ABI: a40f59920b138cd00a5b34308865bfcd8685e1b46e696f36a9c000ed6799c1e6
Installing 54/73 boost-mpl:x64-windows@1.88.0...
Elapsed time to handle boost-mpl:x64-windows: 206 ms
boost-mpl:x64-windows package ABI: 59d22b4ab6c4e0a90766e937e5ec02400324ed8a25b61dfa7bab5276693e36af
Installing 55/73 boost-move:x64-windows@1.88.0...
Elapsed time to handle boost-move:x64-windows: 41.2 ms
boost-move:x64-windows package ABI: 9d145ec1ea570180921b30807dec1935ee6254e6f14b1e2103485cf464d2c8c9
Installing 56/73 boost-optional:x64-windows@1.88.0...
Elapsed time to handle boost-optional:x64-windows: 33.8 ms
boost-optional:x64-windows package ABI: 87ddf87e8e456d0aa986d040e2066a4f3f545c29dc35db81c55e78d1d71e9729
Installing 57/73 boost-mp11:x64-windows@1.88.0...
Elapsed time to handle boost-mp11:x64-windows: 37.9 ms
boost-mp11:x64-windows package ABI: 711a8883cecf2485d86e588827ee9229e9c177905b0a25bba034bc042ab93a20
Installing 58/73 boost-typeof:x64-windows@1.88.0...
Elapsed time to handle boost-typeof:x64-windows: 40.5 ms
boost-typeof:x64-windows package ABI: 02f7518ce9b0680635e4d4dc803622c43b37d248cbc2fef58a3672c3802aaef2
Installing 59/73 boost-detail:x64-windows@1.88.0...
Elapsed time to handle boost-detail:x64-windows: 39.8 ms
boost-detail:x64-windows package ABI: d8a07f20d806fd1bc6d55e44add24abf14a6f84d2539fc7fa4d4ee851a3f72be
Installing 60/73 boost-function-types:x64-windows@1.88.0...
Elapsed time to handle boost-function-types:x64-windows: 45.6 ms
boost-function-types:x64-windows package ABI: cf2f8a53005887d85e63862ab072436790a71cc1684efae75fee490d13ad1708
Installing 61/73 boost-bind:x64-windows@1.88.0...
Elapsed time to handle boost-bind:x64-windows: 39.1 ms
boost-bind:x64-windows package ABI: 5e7f26acf61a0747a1dcba94b5681f165707decb6bc5bce94362e1775c2e4787
Installing 62/73 boost-function:x64-windows@1.88.0...
Elapsed time to handle boost-function:x64-windows: 35.2 ms
boost-function:x64-windows package ABI: d2c0c616dc24d476f9f7e2c68a1858e1371a7b816ad42d8dcc89b7dafe2e570a
Installing 63/73 boost-functional:x64-windows@1.88.0...
Elapsed time to handle boost-functional:x64-windows: 35.8 ms
boost-functional:x64-windows package ABI: 0bff0d7b4556970223227cfa6560a70fdc1c97db54a290252c9c39c92a1ec222
Installing 64/73 boost-describe:x64-windows@1.88.0...
Elapsed time to handle boost-describe:x64-windows: 36.3 ms
boost-describe:x64-windows package ABI: b1ede1106a470a8eb1d0046da9c57c0d5cb8a70c2ae883c30bbd0c65c85ce27d
Installing 65/73 boost-container-hash:x64-windows@1.88.0...
Elapsed time to handle boost-container-hash:x64-windows: 38.4 ms
boost-container-hash:x64-windows package ABI: 3ce7ad9b49618ba032acd2830736e89712f399eece8b56bac05b09c5deef4e60
Installing 66/73 boost-fusion:x64-windows@1.88.0...
Elapsed time to handle boost-fusion:x64-windows: 225 ms
boost-fusion:x64-windows package ABI: 827f71dcb2441ce4c6efda7cdd8fc44e6e438b69fb50003b6e5f29d00150c3b3
Installing 67/73 boost-concept-check:x64-windows@1.88.0...
Elapsed time to handle boost-concept-check:x64-windows: 40.6 ms
boost-concept-check:x64-windows package ABI: 56281c5b8dd0fa94c1df5f61cfad35aa97b664b80968878dd85b730078bb9bca
Installing 68/73 boost-iterator:x64-windows@1.88.0...
Elapsed time to handle boost-iterator:x64-windows: 42.2 ms
boost-iterator:x64-windows package ABI: 344d882d604c7166987e9e36362c01e90b76caa7d7852e5e127d3d69c16cb908
Installing 69/73 boost-integer:x64-windows@1.88.0...
Elapsed time to handle boost-integer:x64-windows: 36.9 ms
boost-integer:x64-windows package ABI: b7febfc3c082789256a7bab2725de3dea557705b705973d7906603abba845b39
Installing 70/73 boost-multi-index:x64-windows@1.88.0...
Elapsed time to handle boost-multi-index:x64-windows: 52.2 ms
boost-multi-index:x64-windows package ABI: e20eb9e6faf07af827d7086256abb37420016a3e0f8c824db7bb1fb809fbef6b
Installing 71/73 boost-lambda:x64-windows@1.88.0...
Elapsed time to handle boost-lambda:x64-windows: 42.2 ms
boost-lambda:x64-windows package ABI: 87860c66b971f6d053282f49c9dd8037aa13544342cd00f9f42bb258e067ef94
Installing 72/73 boost-bimap:x64-windows@1.88.0...
Elapsed time to handle boost-bimap:x64-windows: 59.1 ms
boost-bimap:x64-windows package ABI: dd6683024f173d8db99e2c3b1be00fb509a702b61ddb5ef74dc52fc75c1a6bc7
Installing 73/73 qt-basic-utils[core,qt6]:x64-windows@3.0.0-git...
Elapsed time to handle qt-basic-utils:x64-windows: 77.4 ms
qt-basic-utils:x64-windows package ABI: f20d66ae6af0db1c1521d4ac48ab3a6affe2ddd1566273bf61e2d265dd1062df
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
ICU
MIT
MIT-Modern-Variant
PostgreSQL
Zlib
blessing
bzip2-1.0.6
libpng-2.0
qtbase provides CMake targets:

  # this is heuristically generated, and may not be correct
  find_package(Qt6 CONFIG REQUIRED)
  # note: 37 additional targets are not displayed.
  target_link_libraries(main PRIVATE DB2::DB2 PPS::PPS Oracle::OCI Libb2::Libb2)

  find_package(Qt6Concurrent CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::Concurrent)

  find_package(Qt6ConcurrentPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::ConcurrentPrivate)

  find_package(Qt6Core CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::Core)

  find_package(Qt6CorePrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::CorePrivate)

  find_package(Qt6DBus CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::DBus)

  find_package(Qt6DBusPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::DBusPrivate)

  find_package(Qt6DeviceDiscoverySupportPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::DeviceDiscoverySupportPrivate)

  find_package(Qt6EntryPointPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::EntryPointPrivate Qt6::EntryPointImplementation)

  find_package(Qt6ExampleIconsPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::ExampleIconsPrivate Qt6::ExampleIconsPrivate_resources_1)

  find_package(Qt6ExamplesAssetDownloaderPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::ExamplesAssetDownloaderPrivate)

  find_package(Qt6FbSupportPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::FbSupportPrivate)

  find_package(Qt6Gui CONFIG REQUIRED)
  # note: 5 additional targets are not displayed.
  target_link_libraries(main PRIVATE Qt6::Gui Qt6::QGifPlugin Qt6::QICOPlugin Qt6::QJpegPlugin)

  find_package(Qt6GuiPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::GuiPrivate)

  find_package(Qt6Network CONFIG REQUIRED)
  # note: 1 additional targets are not displayed.
  target_link_libraries(main PRIVATE Qt6::Network Qt6::QNLMNIPlugin Qt6::QSchannelBackendPlugin Qt6::QTlsBackendOpenSSLPlugin)

  find_package(Qt6NetworkPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::NetworkPrivate)

  find_package(Qt6OpenGL CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::OpenGL)

  find_package(Qt6OpenGLPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::OpenGLPrivate)

  find_package(Qt6OpenGLWidgets CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::OpenGLWidgets)

  find_package(Qt6OpenGLWidgetsPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::OpenGLWidgetsPrivate)

  find_package(Qt6PrintSupport CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::PrintSupport)

  find_package(Qt6PrintSupportPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::PrintSupportPrivate)

  find_package(Qt6Sql CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::Sql Qt6::QPSQLDriverPlugin Qt6::QSQLiteDriverPlugin)

  find_package(Qt6SqlPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::SqlPrivate)

  find_package(Qt6Test CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::Test)

  find_package(Qt6TestInternalsPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::TestInternalsPrivate)

  find_package(Qt6TestPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::TestPrivate)

  find_package(Qt6Widgets CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::Widgets Qt6::QModernWindowsStylePlugin)

  find_package(Qt6WidgetsPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::WidgetsPrivate)

  find_package(Qt6Xml CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::Xml)

  find_package(Qt6XmlPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::XmlPrivate)

qttools provides CMake targets:

  # this is heuristically generated, and may not be correct
  find_package(Qt6Designer CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::Designer)

  find_package(Qt6DesignerComponentsPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::DesignerComponentsPrivate)

  find_package(Qt6DesignerPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::DesignerPrivate)

  find_package(Qt6Linguist CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::Linguist)

  find_package(Qt6QDocCatchConversionsPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::QDocCatchConversionsPrivate)

  find_package(Qt6QDocCatchGeneratorsPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::QDocCatchGeneratorsPrivate)

  find_package(Qt6QDocCatchPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::QDocCatchPrivate)

  find_package(Qt6Tools CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::Tools)

  find_package(Qt6UiPlugin CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::UiPlugin)

  find_package(Qt6UiTools CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::UiTools)

  find_package(Qt6UiToolsPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::UiToolsPrivate)

qxt provides CMake targets:

  # this is heuristically generated, and may not be correct
  find_package(libQxt CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qxt::QxtGui Qxt::QxtCore)

qtscxml provides CMake targets:

  # this is heuristically generated, and may not be correct
  find_package(Qt6Scxml CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::Scxml)

  find_package(Qt6ScxmlGlobalPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::ScxmlGlobalPrivate)

  find_package(Qt6ScxmlPrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::ScxmlPrivate)

  find_package(Qt6StateMachine CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::StateMachine)

  find_package(Qt6StateMachinePrivate CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qt6::StateMachinePrivate)

qt-basic-utils provides CMake targets:

  # this is heuristically generated, and may not be correct
  find_package(QtBasicUtils CONFIG REQUIRED)
  target_link_libraries(main PRIVATE Qbu::qbuLog Qbu::qbuBase Qbu::qbuCmdLine Qbu::qbuDataBase)

All requested installations completed successfully in: 5.3 s
-- Running vcpkg install - done
-- The C compiler identification is MSVC 19.44.35217.0
-- The CXX compiler identification is MSVC 19.44.35217.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.44.35207/bin/Hostx64/x64/cl.exe - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.44.35207/bin/Hostx64/x64/cl.exe - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Failed
-- Looking for pthread_create in pthreads
-- Looking for pthread_create in pthreads - not found
-- Looking for pthread_create in pthread
-- Looking for pthread_create in pthread - not found
-- Found Threads: TRUE
-- QT_VERSION_MAJOR=6
testQtBasicUtils_QT_VERSION=6
-- Looking for module: Qt6::Core Qt6Core in
-- Performing Test HAVE_STDATOMIC
-- Performing Test HAVE_STDATOMIC - Success
-- Found WrapAtomic: TRUE
-- Looking for module: Qt6::Widgets Qt6Widgets in
-- Looking for module: Qt6::Xml Qt6Xml in
-- Looking for module: Qt6::Core5Compat Qt6Core5Compat in
-- Looking for module: Qt6::StateMachine Qt6StateMachine in
-- Processing: C:/Users/John/code/testQtBasicUtils/Utilities/Testing/CMakeLists.txt
-- QXT_LIBRARIES= Qxt::QxtCore,Qxt::QxtGui
--
 Properties for TARGET Qxt::QxtCore:
   Qxt::QxtCore.INTERFACE_INCLUDE_DIRECTORIES = "C:/Users/John/code/testQtBasicUtils/build/vcpkg_installed/x64-windows/include/QxtCore;C:/Users/John/code/testQtBasicUtils/build/vcpkg_installed/x64-windows/include"
   Qxt::QxtCore.INTERFACE_LINK_LIBRARIES = "Qt6::Core;Qt6::Gui;Qt6::Core5Compat"
   Qxt::QxtCore.LINK_LIBRARIES = <NOTFOUND>
   Qxt::QxtCore.INTERFACE_COMPILE_DEFINITIONS = <NOTFOUND>
   Qxt::QxtCore.LOCATION = "C:/Users/John/code/testQtBasicUtils/build/vcpkg_installed/x64-windows/debug/bin/QxtCored.dll"
 Properties for TARGET Qxt::QxtGui:
   Qxt::QxtGui.INTERFACE_INCLUDE_DIRECTORIES = "C:/Users/John/code/testQtBasicUtils/build/vcpkg_installed/x64-windows/include/QxtGui;C:/Users/John/code/testQtBasicUtils/build/vcpkg_installed/x64-windows/include"
   Qxt::QxtGui.INTERFACE_LINK_LIBRARIES = "Qt6::Core;Qt6::Gui;Qt6::Widgets;Qt6::Core5Compat;Qxt::QxtCore"
   Qxt::QxtGui.LINK_LIBRARIES = <NOTFOUND>
   Qxt::QxtGui.INTERFACE_COMPILE_DEFINITIONS = <NOTFOUND>
   Qxt::QxtGui.LOCATION = "C:/Users/John/code/testQtBasicUtils/build/vcpkg_installed/x64-windows/debug/bin/QxtGuid.dll"

-- add_definitions(-DQBU_BUILD_DATABASE)
-- Configuring done (67.1s)
-- Generating done (0.4s)
CMake Warning:
  Manually-specified variables were not used by the project:

    SELECTED_QT_VERSION


-- Build files have been written to: C:/Users/John/code/testQtBasicUtils/build
PS C:\Users\John\code\testQtBasicUtils\build>
```

After you have cmake configure it will use the preset you selected and that will setup the CMAKE_TOOLCHAIN for vcpkg witch will have vcpkg install the dependencies listed in the vcpkg.json file in the root folder of the project. Since vcpkg caches the installed binaries many of the dependencies didn't need to be built this time so the install of the dependencies was fast.

## Now build the project:
```powershell
PS C:\Users\John\code\testQtBasicUtils\build> cmake --build .
MSBuild version 17.14.23+b0019275e for .NET Framework

  1>Checking Build System
  Building Custom Rule C:/Users/John/code/testQtBasicUtils/Utilities/Testing/CMakeLists.txt
  cmake_pch.cxx
  basic.cxx
  testxml.cxx
  testxmlimp.cxx
  testUserProps.cxx
  testCommandLineInclude.cxx
  testSetVariable.cxx
  cmdTestFloatOpts.cxx
  testxmlperf.cxx
  testDBExpression.cxx
  testDBCaseStatement.cxx
  Generating Code...
  BasicTest.vcxproj -> C:\Users\John\code\testQtBasicUtils\build\bin\Debug\BasicTest.exe
        Running windeployqt for Debug
EXEC : warning : Translations will not be available due to the following error. [C:\Users\John\code\testQtBasicUtils\build\Utilities\Testing\BasicTest.vcxproj]
  Cannot open C:/Users/John/code/testQtBasicUtils/build/vcpkg_installed/x64-windows/translations/Qt6/catalogs.json
  Adding local dependencyC:/Users/John/code/testQtBasicUtils/build/bin/Debug/QxtCored.dll
  Adding local dependencyC:/Users/John/code/testQtBasicUtils/build/bin/Debug/libpng16d.dll
  Adding local dependencyC:/Users/John/code/testQtBasicUtils/build/bin/Debug/harfbuzz.dll
  Adding local dependencyC:/Users/John/code/testQtBasicUtils/build/bin/Debug/freetyped.dll
  Adding local dependencyC:/Users/John/code/testQtBasicUtils/build/bin/Debug/zlibd1.dll
  Adding local dependencyC:/Users/John/code/testQtBasicUtils/build/bin/Debug/icuind74.dll
  Adding local dependencyC:/Users/John/code/testQtBasicUtils/build/bin/Debug/icuucd74.dll
  Adding local dependencyC:/Users/John/code/testQtBasicUtils/build/bin/Debug/double-conversion.dll
  Adding local dependencyC:/Users/John/code/testQtBasicUtils/build/bin/Debug/pcre2-16d.dll
  Adding local dependencyC:/Users/John/code/testQtBasicUtils/build/bin/Debug/zstd.dll
  C:\Users\John\code\testQtBasicUtils\build\bin\Debug\BasicTest.exe 64 bit, debug executable
EXEC : warning : module icuind74 could not be found [C:\Users\John\code\testQtBasicUtils\build\Utilities\Testing\BasicTest.vcxproj]
EXEC : warning : module icuucd74 could not be found [C:\Users\John\code\testQtBasicUtils\build\Utilities\Testing\BasicTest.vcxproj]
EXEC : warning : module icudtd74 could not be found [C:\Users\John\code\testQtBasicUtils\build\Utilities\Testing\BasicTest.vcxproj]
  Adding in plugin type generic for module: Qt6Gui
  Adding Qt6Network for qtuiotouchplugind.dll from plugin type: generic
  Adding in plugin type iconengines for module: Qt6Gui
  Adding Qt6Svg for qsvgicond.dll from plugin type: iconengines
  Adding in plugin type imageformats for module: Qt6Gui
  Adding in plugin type networkinformation for module: Qt6Network
  Adding in plugin type platforms for module: Qt6Gui
  Adding in plugin type styles for module: Qt6Widgets
  Adding in plugin type tls for module: Qt6Network
  Skipping plugin qopensslbackendd.dll. Use -force-openssl or specify -openssl-root if you want to use it.
  Direct dependencies: Qt6Core Qt6Gui Qt6Widgets Qt6Xml
  All dependencies   : Qt6Core Qt6Gui Qt6Widgets Qt6Xml
  To be deployed     : Qt6Core Qt6Gui Qt6Network Qt6Svg Qt6Widgets Qt6Xml
  icuind74.dll is up to date.
  icuucd74.dll is up to date.
  icudtd74.dll is up to date.
  Qt6Cored.dll is up to date.
  Qt6Guid.dll is up to date.
  Updating Qt6Networkd.dll.
  Updating Qt6Svgd.dll.
EXEC : warning : Could not find any translations in C:\Users\John\code\testQtBasicUtils\build\vcpkg_installed\x64-windows\translations\Qt6 (developer build?) [C:\Users\John
\code\testQtBasicUtils\build\Utilities\Testing\BasicTest.vcxproj]
  Qt6Widgetsd.dll is up to date.
  Qt6Xmld.dll is up to date.
  Updating D3Dcompiler_47.dll.
  Updating dxcompiler.dll.
  Updating dxil.dll.
  Creating directory C:/Users/John/code/testQtBasicUtils/build/bin/Debug/generic.
  Updating qtuiotouchplugind.dll.
  Creating directory C:/Users/John/code/testQtBasicUtils/build/bin/Debug/iconengines.
  Updating qsvgicond.dll.
  Creating directory C:/Users/John/code/testQtBasicUtils/build/bin/Debug/imageformats.
  Updating qgifd.dll.
  Updating qicod.dll.
  Updating qjpegd.dll.
  Updating qsvgd.dll.
  Creating directory C:/Users/John/code/testQtBasicUtils/build/bin/Debug/networkinformation.
  Updating qnetworklistmanagerd.dll.
  Creating directory C:/Users/John/code/testQtBasicUtils/build/bin/Debug/platforms.
  Updating qwindowsd.dll.
  Creating directory C:/Users/John/code/testQtBasicUtils/build/bin/Debug/styles.
  Updating qmodernwindowsstyled.dll.
  Creating directory C:/Users/John/code/testQtBasicUtils/build/bin/Debug/tls.
  Updating qcertonlybackendd.dll.
  Updating qschannelbackendd.dll.
  Creating C:\Users\John\code\testQtBasicUtils\build\bin\Debug\translations...
  .
  Building Custom Rule C:/Users/John/code/testQtBasicUtils/CMakeLists.txt
PS C:\Users\John\code\testQtBasicUtils\build>
```

## Now run the unit tests:
```powershell
PS C:\Users\John\code\testQtBasicUtils\build> cmake --build . --target RUN_TESTS
MSBuild version 17.14.23+b0019275e for .NET Framework

  1>
  Test project C:/Users/John/code/testQtBasicUtils/build
        Start  1: DBSingleQuote0
   1/98 Test  #1: DBSingleQuote0 ...................   Passed    1.72 sec
        Start  2: DBSingleQuote0_WF
   2/98 Test  #2: DBSingleQuote0_WF ................   Passed    0.05 sec
        Start  3: DBSingleQuote1
   3/98 Test  #3: DBSingleQuote1 ...................   Passed    0.04 sec
        Start  4: DBSingleQuote1_WF
   4/98 Test  #4: DBSingleQuote1_WF ................   Passed    0.04 sec
        Start  5: DBSingleQuote2
   5/98 Test  #5: DBSingleQuote2 ...................   Passed    0.15 sec
        Start  6: DBSingleQuote2_WF
   6/98 Test  #6: DBSingleQuote2_WF ................   Passed    0.04 sec
        Start  7: DBSingleQuote3
   7/98 Test  #7: DBSingleQuote3 ...................   Passed    0.05 sec
        Start  8: DBSingleQuote3_WF
   8/98 Test  #8: DBSingleQuote3_WF ................   Passed    0.09 sec
        Start  9: DBSingleQuote4
   9/98 Test  #9: DBSingleQuote4 ...................   Passed    0.06 sec
        Start 10: DBSingleQuote4_WF
  10/98 Test #10: DBSingleQuote4_WF ................   Passed    0.06 sec
        Start 11: DBSingleQuote5
  11/98 Test #11: DBSingleQuote5 ...................   Passed    0.05 sec
        Start 12: DBSingleQuote5_WF
  12/98 Test #12: DBSingleQuote5_WF ................   Passed    0.14 sec
        Start 13: DBSingleQuote6
  13/98 Test #13: DBSingleQuote6 ...................   Passed    0.05 sec
        Start 14: DBSingleQuote6_WF
  14/98 Test #14: DBSingleQuote6_WF ................   Passed    0.05 sec
        Start 15: DBSingleQuote7
  15/98 Test #15: DBSingleQuote7 ...................   Passed    0.06 sec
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
  23/98 Test #23: DBSingleQuote12 ..................   Passed    0.05 sec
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
  29/98 Test #29: DBSingleQuote18 ..................   Passed    0.05 sec
        Start 30: DBSingleQuote19
  30/98 Test #30: DBSingleQuote19 ..................   Passed    0.05 sec
        Start 31: StringOpts0
  31/98 Test #31: StringOpts0 ......................   Passed    0.06 sec
        Start 32: StringOpts1
  32/98 Test #32: StringOpts1 ......................   Passed    0.05 sec
        Start 33: StringOpts2
  33/98 Test #33: StringOpts2 ......................   Passed    0.06 sec
        Start 34: StringOpts3
  34/98 Test #34: StringOpts3 ......................   Passed    0.06 sec
        Start 35: SetVariable0
  35/98 Test #35: SetVariable0 .....................   Passed    0.06 sec
        Start 36: SetVariable1
  36/98 Test #36: SetVariable1 .....................   Passed    0.06 sec
        Start 37: InvalidOpt0
  37/98 Test #37: InvalidOpt0 ......................   Passed    0.05 sec
        Start 38: InvalidOpt1
  38/98 Test #38: InvalidOpt1 ......................   Passed    0.15 sec
        Start 39: InvalidOpt2
  39/98 Test #39: InvalidOpt2 ......................   Passed    0.15 sec
        Start 40: Test0
  40/98 Test #40: Test0 ............................   Passed    0.05 sec
        Start 41: Test1
  41/98 Test #41: Test1 ............................   Passed    0.05 sec
        Start 42: StringListArg0
  42/98 Test #42: StringListArg0 ...................   Passed    0.15 sec
        Start 43: StringListArg1
  43/98 Test #43: StringListArg1 ...................   Passed    0.04 sec
        Start 44: StringListOpt0
  44/98 Test #44: StringListOpt0 ...................   Passed    0.05 sec
        Start 45: StringListOpt1
  45/98 Test #45: StringListOpt1 ...................   Passed    0.05 sec
        Start 46: PropMap0
  46/98 Test #46: PropMap0 .........................   Passed    0.04 sec
        Start 47: PropMap1
  47/98 Test #47: PropMap1 .........................   Passed    0.15 sec
        Start 48: BoolOpt1
  48/98 Test #48: BoolOpt1 .........................   Passed    0.06 sec
        Start 49: BoolOpt2
  49/98 Test #49: BoolOpt2 .........................   Passed    0.05 sec
        Start 50: ExtBoolOpt1
  50/98 Test #50: ExtBoolOpt1 ......................   Passed    0.04 sec
        Start 51: ExtBoolOpt2
  51/98 Test #51: ExtBoolOpt2 ......................   Passed    0.07 sec
        Start 52: ExtBoolOpt3
  52/98 Test #52: ExtBoolOpt3 ......................   Passed    0.05 sec
        Start 53: ExtBoolOpt4
  53/98 Test #53: ExtBoolOpt4 ......................   Passed    0.05 sec
        Start 54: ExtBoolOpt5
  54/98 Test #54: ExtBoolOpt5 ......................   Passed    0.05 sec
        Start 55: FloatArgs0
  55/98 Test #55: FloatArgs0 .......................   Passed    0.05 sec
        Start 56: FloatArgs1
  56/98 Test #56: FloatArgs1 .......................   Passed    0.05 sec
        Start 57: FloatArgs2
  57/98 Test #57: FloatArgs2 .......................   Passed    0.18 sec
        Start 58: FloatArgs3
  58/98 Test #58: FloatArgs3 .......................   Passed    0.14 sec
        Start 59: FloatArgs4
  59/98 Test #59: FloatArgs4 .......................   Passed    0.04 sec
        Start 60: FloatArgs5
  60/98 Test #60: FloatArgs5 .......................   Passed    0.05 sec
        Start 61: FloatArgs6
  61/98 Test #61: FloatArgs6 .......................   Passed    0.05 sec
        Start 62: FloatArgs7
  62/98 Test #62: FloatArgs7 .......................   Passed    0.05 sec
        Start 63: FloatArgs8
  63/98 Test #63: FloatArgs8 .......................   Passed    0.05 sec
        Start 64: DoubleArgs0
  64/98 Test #64: DoubleArgs0 ......................   Passed    0.15 sec
        Start 65: DoubleArgs1
  65/98 Test #65: DoubleArgs1 ......................   Passed    0.04 sec
        Start 66: DoubleArgs2
  66/98 Test #66: DoubleArgs2 ......................   Passed    0.05 sec
        Start 67: DoubleArgs3
  67/98 Test #67: DoubleArgs3 ......................   Passed    0.14 sec
        Start 68: DoubleArgs4
  68/98 Test #68: DoubleArgs4 ......................   Passed    0.05 sec
        Start 69: DoubleArgs5
  69/98 Test #69: DoubleArgs5 ......................   Passed    0.05 sec
        Start 70: DoubleArgs6
  70/98 Test #70: DoubleArgs6 ......................   Passed    0.05 sec
        Start 71: DoubleArgs7
  71/98 Test #71: DoubleArgs7 ......................   Passed    0.05 sec
        Start 72: DoubleArgs8
  72/98 Test #72: DoubleArgs8 ......................   Passed    0.05 sec
        Start 73: XMLExport0
  73/98 Test #73: XMLExport0 .......................   Passed    0.05 sec
        Start 74: XMLExport1
  74/98 Test #74: XMLExport1 .......................   Passed    0.05 sec
        Start 75: XMLExport2
  75/98 Test #75: XMLExport2 .......................   Passed    0.05 sec
        Start 76: XMLExport3
  76/98 Test #76: XMLExport3 .......................   Passed    0.05 sec
        Start 77: XMLExport4
  77/98 Test #77: XMLExport4 .......................   Passed    0.14 sec
        Start 78: XMLExport5
  78/98 Test #78: XMLExport5 .......................   Passed    0.15 sec
        Start 79: XMLExport6
  79/98 Test #79: XMLExport6 .......................   Passed    0.04 sec
        Start 80: XMLExport7
  80/98 Test #80: XMLExport7 .......................   Passed    0.05 sec
        Start 81: XMLExport8
  81/98 Test #81: XMLExport8 .......................   Passed    0.05 sec
        Start 82: XMLExport9
  82/98 Test #82: XMLExport9 .......................   Passed    0.05 sec
        Start 83: XMLExport10
  83/98 Test #83: XMLExport10 ......................   Passed    0.05 sec
        Start 84: XMLExport11
  84/98 Test #84: XMLExport11 ......................   Passed    0.05 sec
        Start 85: XMLImport0
  85/98 Test #85: XMLImport0 .......................   Passed    0.05 sec
        Start 86: XMLPerformance0
  86/98 Test #86: XMLPerformance0 ..................   Passed   45.94 sec
        Start 87: UserProp0
  87/98 Test #87: UserProp0 ........................   Passed    0.06 sec
        Start 88: UserProp1
  88/98 Test #88: UserProp1 ........................   Passed    0.04 sec
        Start 89: UserProp2
  89/98 Test #89: UserProp2 ........................   Passed    0.04 sec
        Start 90: UserProp3
  90/98 Test #90: UserProp3 ........................   Passed    0.04 sec
        Start 91: UserProp4
  91/98 Test #91: UserProp4 ........................   Passed    0.04 sec
        Start 92: UserProp5
  92/98 Test #92: UserProp5 ........................   Passed    0.05 sec
        Start 93: UserProp6
  93/98 Test #93: UserProp6 ........................   Passed    0.15 sec
        Start 94: UserProp7
  94/98 Test #94: UserProp7 ........................   Passed    0.15 sec
        Start 95: UserProp8_PropMap_operator=
  95/98 Test #95: UserProp8_PropMap_operator= ......   Passed    0.04 sec
        Start 96: UserProp9_PropList_operator=
  96/98 Test #96: UserProp9_PropList_operator= .....   Passed    0.14 sec
        Start 97: UserProp10
  97/98 Test #97: UserProp10 .......................   Passed    0.04 sec
        Start 98: UserProp11
  98/98 Test #98: UserProp11 .......................   Passed    0.04 sec

  100% tests passed, 0 tests failed out of 98

  Total Test time (real) =  53.94 sec
PS C:\Users\John\code\testQtBasicUtils\build>
```
**Note:** On MSVC the tests are in the **RUN_TESTS** target. On other systems its the **test** target.