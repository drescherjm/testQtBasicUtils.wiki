## It seems to build the qt5 feature you need to execute cmake twice. First with VCPKG_MANIFEST_INSTALL=OFF
```bash
john@vmubuntu:~/qt5proj/testQtBasicUtils/build$ cmake -S .. -B . -DVCPKG_MANIFEST_INSTALL=OFF -DVCPKG_MANIFEST_NO_DEFAULT_FEATURES=ON -DSELECT_QT_VERSION="Qt5" --preset qt5-vcpkg-ninja
Preset CMake variables:

  CMAKE_TOOLCHAIN_FILE:FILEPATH="/home/john/qt5proj/testQtBasicUtils/../vcpkg/scripts/buildsystems/vcpkg.cmake"
  SELECTED_QT_VERSION="Qt5"
  VCPKG_MANIFEST_FEATURES="qt5"

-- Current=Qt5 Last=Qt5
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
CMake Error at /home/john/qt5proj/vcpkg/scripts/buildsystems/vcpkg.cmake:898 (_find_package):
  Could not find a package configuration file provided by "QT" with any of
  the following names:

    Qt5Config.cmake
    qt5-config.cmake

  Add the installation prefix of "QT" to CMAKE_PREFIX_PATH or set "QT_DIR" to
  a directory containing one of the above files.  If "QT" provides a separate
  development package or SDK, be sure it has been installed.
Call Stack (most recent call first):
  CMake/SupportQt56.cmake:2 (find_package)
  CMakeLists.txt:27 (include)


-- Configuring incomplete, errors occurred!
```
## Then with VCPKG_MANIFEST_INSTALL=ON
```bash
john@vmubuntu:~/qt5proj/testQtBasicUtils/build$ cmake -S .. -B . -DVCPKG_MANIFEST_INSTALL=ON -DVCPKG_MANIFEST_NO_DEFAULT_FEATURES=ON -DSELECT_QT_VERSION="Qt5" --preset qt5-vcpkg-ninja
Preset CMake variables:

  CMAKE_TOOLCHAIN_FILE:FILEPATH="/home/john/qt5proj/testQtBasicUtils/../vcpkg/scripts/buildsystems/vcpkg.cmake"
  SELECTED_QT_VERSION="Qt5"
  VCPKG_MANIFEST_FEATURES="qt5"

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
  * cmake-modules:x64-linux@1.0.0 -- /home/john/qt5proj/testQtBasicUtils/vcpkg/ports/cmake-modules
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
    linuxdeployqt[core,qt5]:x64-linux@10.1.5 -- /home/john/qt5proj/testQtBasicUtils/vcpkg/ports/linuxdeployqt
  * lz4:x64-linux@1.10.0
  * opengl:x64-linux@2022-12-04#3
  * opengl-registry:x64-linux@2024-02-10#1
  * openssl:x64-linux@3.5.3
  * pcre2[core,jit,platform-default-features]:x64-linux@10.46
  * pkgconf:x64-linux@2.5.1#2
  * pthread:x64-linux@3.0.0#2
  * pthreads:x64-linux@3.0.0#14
    qt-basic-utils[core,qt5]:x64-linux@3.0.0-git -- /home/john/qt5proj/testQtBasicUtils/vcpkg/ports/qt-basic-utils
    qt5-base[core,openssl,sqlite3plugin]:x64-linux@5.15.17#2
  * qt5-declarative[core,platform-default-features]:x64-linux@5.15.17
  * qt5-imageformats[core,tiff,webp]:x64-linux@5.15.17
  * qt5-svg:x64-linux@5.15.17
    qt5-tools:x64-linux@5.15.17#1
  * qt5-x11extras:x64-linux@5.15.17
  * qxt[core,qt5]:x64-linux@7.0.0-git -- /home/john/qt5proj/testQtBasicUtils/vcpkg/ports/qxt
  * sqlite3[core,json1]:x64-linux@3.50.4
  * tiff[core,jpeg,lzma,zip]:x64-linux@4.7.1
  * vcpkg-boost:x64-linux@2025-03-29
  * vcpkg-cmake:x64-linux@2024-04-23
  * vcpkg-cmake-config:x64-linux@2024-05-23
  * vcpkg-cmake-get-vars:x64-linux@2025-05-29
  * vcpkg-make:x64-linux@2025-09-19
  * vcpkg-pkgconfig-get-modules:x64-linux@2024-04-03
  * vcpkg-tool-meson:x64-linux@1.9.0#1
  * zlib:x64-linux@1.3.1
  * zstd:x64-linux@1.5.7
Additional packages (*) will be modified to complete this operation.
Restored 89 package(s) from /home/john/.cache/vcpkg/archives in 12 s. Use --debug to see more details.
Installing 1/89 vcpkg-cmake-config:x64-linux@2024-05-23...
Elapsed time to handle vcpkg-cmake-config:x64-linux: 323 us
vcpkg-cmake-config:x64-linux package ABI: 588c5d1a929ad1e193a1349413fd35c9ad5788f3b8acfaba21c9130a9caa91df
Installing 2/89 vcpkg-cmake:x64-linux@2024-04-23...
Elapsed time to handle vcpkg-cmake:x64-linux: 225 us
vcpkg-cmake:x64-linux package ABI: 52eea7178d0e55d9ff1dd49317c64d0a4d5dfcb381d5c2d635806b7f216a2912
Installing 3/89 sqlite3[core,json1]:x64-linux@3.50.4...
Elapsed time to handle sqlite3:x64-linux: 520 us
sqlite3:x64-linux package ABI: d154e36648cd6d206b83f0d2f155490dc562cff78feb69991e99ba8998557578
Installing 4/89 vcpkg-cmake-get-vars:x64-linux@2025-05-29...
Elapsed time to handle vcpkg-cmake-get-vars:x64-linux: 271 us
vcpkg-cmake-get-vars:x64-linux package ABI: 4f85d75182807bbaab3f26d4d2acb4b4fe2da3b2426f8678277e8ac06dbaef91
Installing 5/89 openssl:x64-linux@3.5.3...
Elapsed time to handle openssl:x64-linux: 2.18 ms
openssl:x64-linux package ABI: 4fe1d7d99f953a0b347f2e2260e5b828afb89e565ada01826cef6ee31bae5f59
Installing 6/89 zlib:x64-linux@1.3.1...
Elapsed time to handle zlib:x64-linux: 487 us
zlib:x64-linux package ABI: ae97e994dfdb6da3d0dfa7840d5c713ac52ae6479bbfc677a503be294852a84d
Installing 7/89 vcpkg-tool-meson:x64-linux@1.9.0#1...
Elapsed time to handle vcpkg-tool-meson:x64-linux: 367 us
vcpkg-tool-meson:x64-linux package ABI: a85622768c6aaa275f014ef771f78bb0dea91c782b5d26d24e6a1e85c7328101
Installing 8/89 pkgconf:x64-linux@2.5.1#2...
Elapsed time to handle pkgconf:x64-linux: 623 us
pkgconf:x64-linux package ABI: 9182380e2d1963c1f0ac25669aab459535211669f3b0baa6a9e9ad800dc31e4d
Installing 9/89 vcpkg-pkgconfig-get-modules:x64-linux@2024-04-03...
Elapsed time to handle vcpkg-pkgconfig-get-modules:x64-linux: 317 us
vcpkg-pkgconfig-get-modules:x64-linux package ABI: ee3e2ffd56ad8a4e48acb4be9ad3302cce58fcc348ccda825751cc9b67461878
Installing 10/89 pcre2[core,jit,platform-default-features]:x64-linux@10.46...
Elapsed time to handle pcre2:x64-linux: 2.12 ms
pcre2:x64-linux package ABI: 260649ef1bcee1438386c8ef7b3e3cad02269f9f6d149c9680f4605f3a042614
Installing 11/89 egl-registry:x64-linux@2024-01-25...
Elapsed time to handle egl-registry:x64-linux: 574 us
egl-registry:x64-linux package ABI: b76a4425da42974b7438631557a6cc62280162eab2b8e0be495ba193aac9ee79
Installing 12/89 opengl-registry:x64-linux@2024-02-10#1...
Elapsed time to handle opengl-registry:x64-linux: 925 us
opengl-registry:x64-linux package ABI: 1b3faceb2cab6eb6bb74180bae3b8e416313b4749a6587610b031e7a3163c6bb
Installing 13/89 opengl:x64-linux@2022-12-04#3...
Elapsed time to handle opengl:x64-linux: 426 us
opengl:x64-linux package ABI: 35098fd1c21363437333b31a1d117eeca15612565a198945537410813da00092
Installing 14/89 libpng:x64-linux@1.6.50...
Elapsed time to handle libpng:x64-linux: 868 us
libpng:x64-linux package ABI: 4e6f8b66731368608d853f7e669d9713de0cbada96803173d580d3bb7c30052a
Installing 15/89 libjpeg-turbo:x64-linux@3.1.2...
Elapsed time to handle libjpeg-turbo:x64-linux: 855 us
libjpeg-turbo:x64-linux package ABI: 1cf6e733d502f17efb58cf1b4c79a873b6d4a320cac5c82de5529acfea1fbde8
Installing 16/89 bzip2[core,tool]:x64-linux@1.0.8#6...
Elapsed time to handle bzip2:x64-linux: 787 us
bzip2:x64-linux package ABI: 981818aec301c046b64821a97a096287f2c9960f6424c19094b901f153b36a65
Installing 17/89 brotli:x64-linux@1.1.0#1...
Elapsed time to handle brotli:x64-linux: 990 us
brotli:x64-linux package ABI: 7949d76338ef1b581740d1808636ffc440b1921576d17db159632af4ec6a34dd
Installing 18/89 freetype[brotli,bzip2,core,png,zlib]:x64-linux@2.13.3...
Elapsed time to handle freetype:x64-linux: 1.61 ms
freetype:x64-linux package ABI: d39778b9a214ccf46ff88122c97eedb4dc97fc46c75a29af52f103a05a48411b
Installing 19/89 harfbuzz[core,freetype]:x64-linux@11.3.3...
Elapsed time to handle harfbuzz:x64-linux: 1.28 ms
harfbuzz:x64-linux package ABI: 2f55b19f66a9ee831f27824e312827ba27c75f1d7cb1648023fb363cf28661e8
Installing 20/89 pthreads:x64-linux@3.0.0#14...
Elapsed time to handle pthreads:x64-linux: 581 us
pthreads:x64-linux package ABI: 642f9a4491aa1b9232cb2e5cda2b541a9ea0f1f3c40f834f2fb51935a90ca0ae
Installing 21/89 pthread:x64-linux@3.0.0#2...
Elapsed time to handle pthread:x64-linux: 548 us
pthread:x64-linux package ABI: 19ebf9e2886d862a04f3fb246d2bdb2ac0abb3b8f1b4d28d001f348e768d830f
Installing 22/89 libuuid:x64-linux@1.0.3#15...
Elapsed time to handle libuuid:x64-linux: 866 us
libuuid:x64-linux package ABI: bd32ea2ceae5554d7e5ca4e69daec5fc1cfb3c2ae200eac0fe4ee735af724524
Installing 23/89 libiconv:x64-linux@1.18#2...
Elapsed time to handle libiconv:x64-linux: 689 us
libiconv:x64-linux package ABI: ac994194da2d12483ba753ef09a1d4546ceb411513a1262500f9a4fef9a88a68
Installing 24/89 vcpkg-make:x64-linux@2025-09-19...
Elapsed time to handle vcpkg-make:x64-linux: 751 us
vcpkg-make:x64-linux package ABI: 58b152f914f12d89aa8759c56922520ea4b68ad9656b7cd75eee47800029cdc7
Installing 25/89 gperf:x64-linux@3.3...
Elapsed time to handle gperf:x64-linux: 758 us
gperf:x64-linux package ABI: d4b0df55182fc19028235d7fb7b522af24bef398641728d4a69b0cf9d8842c08
Installing 26/89 expat:x64-linux@2.7.3...
Elapsed time to handle expat:x64-linux: 914 us
expat:x64-linux package ABI: bc20ac48dce0aba72f098744d0eb26523688a68d3ce6779ced8f8cc58f7aeaec
Installing 27/89 dirent:x64-linux@1.26...
Elapsed time to handle dirent:x64-linux: 648 us
dirent:x64-linux package ABI: 636f21c19b5d10bbfc21228dd54ed7a9d0aff61e5da8c2098df8ce8196574083
Installing 28/89 fontconfig:x64-linux@2.15.0#4...
Elapsed time to handle fontconfig:x64-linux: 1.72 ms
fontconfig:x64-linux package ABI: ed537780403ff90f3d7f2042078cc4d165bab3cc7a1f62f2610245fe0a650326
Installing 29/89 double-conversion:x64-linux@3.3.1...
Elapsed time to handle double-conversion:x64-linux: 1.04 ms
double-conversion:x64-linux package ABI: 91a831bf3f65223e27cc893795dd77ae1e7051255df29ad7b7b8cd1d04e2c937
Installing 30/89 zstd:x64-linux@1.5.7...
Elapsed time to handle zstd:x64-linux: 1.01 ms
zstd:x64-linux package ABI: 331be2045feb54b5b76422cb84906bef47986b8a27fe0bfd388baa66770d9b9d
Installing 31/89 lz4:x64-linux@1.10.0...
Elapsed time to handle lz4:x64-linux: 1.14 ms
lz4:x64-linux package ABI: a48e043cce02733450b27b723bea2e44b6441e6b24e44e898a1058d5c72b749c
Installing 32/89 libxcrypt:x64-linux@4.4.38#1...
Elapsed time to handle libxcrypt:x64-linux: 1.27 ms
libxcrypt:x64-linux package ABI: ffbd02c7aaa2a7cd5660661aef143b1801ced6b33555955e21c0d0ced2140e7c
Installing 33/89 libmount:x64-linux@2.40...
Elapsed time to handle libmount:x64-linux: 1.18 ms
libmount:x64-linux package ABI: 1f43299337858391772b27b08c86499ef4e2402f92891bc6660dc66a820015e9
Installing 34/89 liblzma:x64-linux@5.8.1...
Elapsed time to handle liblzma:x64-linux: 1.56 ms
liblzma:x64-linux package ABI: 3c55dff0d443737fa917e87133648772dca6fdd56509f7e53e903e23fc4ce888
Installing 35/89 libcap:x64-linux@2.73#1...
Elapsed time to handle libcap:x64-linux: 1.33 ms
libcap:x64-linux package ABI: 2d3d32ccfe2e27d79d22d9b5a0ef16f61ba82df246f7c120aa8d690240c29b10
Installing 36/89 libsystemd:x64-linux@257.8...
Elapsed time to handle libsystemd:x64-linux: 1.3 ms
libsystemd:x64-linux package ABI: 259461ed819192abb155e294ddd7bb17d751409377025eae089d96b350e91f25
Installing 37/89 dbus[core,systemd]:x64-linux@1.16.2#2...
Elapsed time to handle dbus:x64-linux: 2.17 ms
dbus:x64-linux package ABI: e2ff1eb54df5fc5fd38c847873f904e4d0792a6a405501ff9ad6f0c539bcb93c
Installing 38/89 libffi:x64-linux@3.5.2...
Elapsed time to handle libffi:x64-linux: 1.28 ms
libffi:x64-linux package ABI: 4870e90b63ece9b156231d7217b4bb4935b86e03c764b10225f98e7c8dc8eab0
Installing 39/89 gettext-libintl:x64-linux@0.22.5#4...
Elapsed time to handle gettext-libintl:x64-linux: 962 us
gettext-libintl:x64-linux package ABI: 32d62fa6cb17096c6252067f96e956e4d9e845bc703ad90789c6d50fcc876ce1
Installing 40/89 gettext[core,tools]:x64-linux@0.22.5#3...
Elapsed time to handle gettext:x64-linux: 5.04 ms
gettext:x64-linux package ABI: 5bda374f6eae4173ed2a56a11e843c85ae918981e8ac7cf56ca1917501c8230d
Installing 41/89 glib:x64-linux@2.84.2#2...
Elapsed time to handle glib:x64-linux: 15.5 ms
glib:x64-linux package ABI: ea15ebf9ec5e16b6b62e546617052ccd26d75a83260041419a444173b21383ef
Installing 42/89 at-spi2-core:x64-linux@2.44.1#3...
Elapsed time to handle at-spi2-core:x64-linux: 2.2 ms
at-spi2-core:x64-linux package ABI: 984117fee88c3b3103e4c33e7d3c2f24b35a1194bcae70eea56e3f047a07318b
Installing 43/89 qt5-base[core,openssl,sqlite3plugin]:x64-linux@5.15.17#2...
Elapsed time to handle qt5-base:x64-linux: 73.5 ms
qt5-base:x64-linux package ABI: fddef2618c583b6a693d804c58f58c2c47a86fb525f7fa30d103e246a5c35494
Installing 44/89 qt5-svg:x64-linux@5.15.17...
Elapsed time to handle qt5-svg:x64-linux: 5.97 ms
qt5-svg:x64-linux package ABI: 754c2fcac3f8c0e9994cc5d718753a5d4af0a1fc31c8f83bc2095fdafb3d6829
Installing 45/89 libwebp[core,libwebpmux,nearlossless,simd]:x64-linux@1.6.0#1...
Elapsed time to handle libwebp:x64-linux: 5.81 ms
libwebp:x64-linux package ABI: 24a266ac3a411261dbe9f93a1926bde39d6b1a09b5bb45895e99840482fe774a
Installing 46/89 tiff[core,jpeg,lzma,zip]:x64-linux@4.7.1...
Elapsed time to handle tiff:x64-linux: 7.22 ms
tiff:x64-linux package ABI: 6ba368cd42576b66315c2c427eee270c46edb2ddd638b3da74a11bb9f7df54f9
Installing 47/89 qt5-imageformats[core,tiff,webp]:x64-linux@5.15.17...
Elapsed time to handle qt5-imageformats:x64-linux: 8.45 ms
qt5-imageformats:x64-linux package ABI: a9f834810e1a8835d2dffa386ace59f8e267f6e3d07b73770e4744f8532a872f
Installing 48/89 qt5-declarative[core,platform-default-features]:x64-linux@5.15.17...
Elapsed time to handle qt5-declarative:x64-linux: 26.5 ms
qt5-declarative:x64-linux package ABI: 357b0d22a76afc43da7882ca5e45abd7ed9f9f7844c867a35a5d35fc3b6561bf
Installing 49/89 qt5-tools:x64-linux@5.15.17#1...
Elapsed time to handle qt5-tools:x64-linux: 10.6 ms
qt5-tools:x64-linux package ABI: 12744a7593ca9f3738324e0842b7b1f4e450fceb6989af54e46a7e3da20c2f68
Installing 50/89 linuxdeployqt[core,qt5]:x64-linux@10.1.5...
Elapsed time to handle linuxdeployqt:x64-linux: 5.9 ms
linuxdeployqt:x64-linux package ABI: 281dfcd32559d8d86cc8c51db16bc67abee7fd710f93f5318a6fe1828ea830b8
Installing 51/89 qt5-x11extras:x64-linux@5.15.17...
Elapsed time to handle qt5-x11extras:x64-linux: 6.24 ms
qt5-x11extras:x64-linux package ABI: 5b726243bfc02fb0ed81ba76c8edba46faa6baef2136ca70f53f04a41bd4b567
Installing 52/89 qxt[core,qt5]:x64-linux@7.0.0-git...
Elapsed time to handle qxt:x64-linux: 10.6 ms
qxt:x64-linux package ABI: 0d515b9b4be06145bd30b3c32b9027a4e375e848336cc7a99c48bf0d17e612b6
Installing 53/89 cmake-modules:x64-linux@1.0.0...
Elapsed time to handle cmake-modules:x64-linux: 7.02 ms
cmake-modules:x64-linux package ABI: ffc8005bd1db272b475e82be2d311a392a86f99deee4aa30eb63d371e8e1be4c
Installing 54/89 vcpkg-boost:x64-linux@2025-03-29...
Elapsed time to handle vcpkg-boost:x64-linux: 5.47 ms
vcpkg-boost:x64-linux package ABI: baeb3e97b6ac5efd26de3f165323a587ddb513bb894f36f4a5e0d3140d651975
Installing 55/89 boost-uninstall:x64-linux@1.88.0...
Elapsed time to handle boost-uninstall:x64-linux: 6.35 ms
boost-uninstall:x64-linux package ABI: e089b08c28eb35dc10574e25bd57a811861577f25de6d84e9740a8de24e991f1
Installing 56/89 boost-cmake:x64-linux@1.88.0...
Elapsed time to handle boost-cmake:x64-linux: 5.97 ms
boost-cmake:x64-linux package ABI: 610e1a81017d6dbef87568ce81e374522666e134be2d3bf9eea285e7d6307516
Installing 57/89 boost-headers:x64-linux@1.88.0...
Elapsed time to handle boost-headers:x64-linux: 6.09 ms
boost-headers:x64-linux package ABI: 9371fc17b5c2e00ed1e78707126c375da74301e469aab6c2535820218a5ba91a
Installing 58/89 boost-config:x64-linux@1.88.0...
Elapsed time to handle boost-config:x64-linux: 9.84 ms
boost-config:x64-linux package ABI: 8ba49ff4682d946575bbe89a01c302779155f1d2092afe4725f52abfaa7dfff2
Installing 59/89 boost-static-assert:x64-linux@1.88.0...
Elapsed time to handle boost-static-assert:x64-linux: 6.24 ms
boost-static-assert:x64-linux package ABI: 55af35721311e473a75db6fde132fae8290d388f21468cfa914e140f66836ef0
Installing 60/89 boost-type-traits:x64-linux@1.88.0...
Elapsed time to handle boost-type-traits:x64-linux: 9.34 ms
boost-type-traits:x64-linux package ABI: 869e831df8e546634283d4f7ae8b030e2de7f9f9c8b462314e3c6e562a8d5490
Installing 61/89 boost-assert:x64-linux@1.88.0...
Elapsed time to handle boost-assert:x64-linux: 6.46 ms
boost-assert:x64-linux package ABI: 49eda7c10d4060b5d74743390346958cb7a74688605c2a853cff73466f8bb80a
Installing 62/89 boost-throw-exception:x64-linux@1.88.0...
Elapsed time to handle boost-throw-exception:x64-linux: 6.42 ms
boost-throw-exception:x64-linux package ABI: 8269593b37192700b6c1212064de1689e1aafa676f065637d8ec3d05ef9b64b1
Installing 63/89 boost-preprocessor:x64-linux@1.88.0...
Elapsed time to handle boost-preprocessor:x64-linux: 12.5 ms
boost-preprocessor:x64-linux package ABI: f727ffe1d095bbc3881b7c4345977f5bae2f63b1c9b66c6d45490714293f843d
Installing 64/89 boost-io:x64-linux@1.88.0...
Elapsed time to handle boost-io:x64-linux: 7.83 ms
boost-io:x64-linux package ABI: c2b50ad0d97d6fe31a5bc2eb59aefc141cd858473c9eab9933170da485152da3
Installing 65/89 boost-core:x64-linux@1.88.0...
Elapsed time to handle boost-core:x64-linux: 7.54 ms
boost-core:x64-linux package ABI: 82793301d7d731630a8a65ff11d9db395eae105ca7f5bfe2332837f2985f3852
Installing 66/89 boost-utility:x64-linux@1.88.0...
Elapsed time to handle boost-utility:x64-linux: 7.14 ms
boost-utility:x64-linux package ABI: c9141d1cddea9236f81b90fad36ed4cd638876d42e4c3a76eb8c62b3b27c009c
Installing 67/89 boost-tuple:x64-linux@1.88.0...
Elapsed time to handle boost-tuple:x64-linux: 7.56 ms
boost-tuple:x64-linux package ABI: 84a276b8f81f9696926ae67aae70e25fe4f43b31fd12d621130843a6800a8928
Installing 68/89 boost-smart-ptr:x64-linux@1.88.0...
Elapsed time to handle boost-smart-ptr:x64-linux: 8.41 ms
boost-smart-ptr:x64-linux package ABI: d552ec2585b437fcedb1d140552cc6245c22bffbe9f6b0510472b23a92897d48
Installing 69/89 boost-predef:x64-linux@1.88.0...
Elapsed time to handle boost-predef:x64-linux: 8.93 ms
boost-predef:x64-linux package ABI: 2ac084404c9e1c8c7e32f9384551ba90b4f9536f767b4dbdc3739eaddc0a5aad
Installing 70/89 boost-mpl:x64-linux@1.88.0...
Elapsed time to handle boost-mpl:x64-linux: 20.2 ms
boost-mpl:x64-linux package ABI: 3b61cde2865f3923a5e1367252727e2dc4ab43e09593a0cb57e41cb7d609baf4
Installing 71/89 boost-move:x64-linux@1.88.0...
Elapsed time to handle boost-move:x64-linux: 8.74 ms
boost-move:x64-linux package ABI: dcd697cb217bd79778b173f7242567818c4021208139e3f1bbe6b292aed3608e
Installing 72/89 boost-optional:x64-linux@1.88.0...
Elapsed time to handle boost-optional:x64-linux: 8.01 ms
boost-optional:x64-linux package ABI: e95a3a879533d5fd33dc2537af7a08c3d7a4e75bceff1eaa9be338632a9726ea
Installing 73/89 boost-mp11:x64-linux@1.88.0...
Elapsed time to handle boost-mp11:x64-linux: 8.19 ms
boost-mp11:x64-linux package ABI: f6daa49fadcf05e108dc9d0b597a3ab440d73e59f9b5adb5013a1697ee3d8084
Installing 74/89 boost-typeof:x64-linux@1.88.0...
Elapsed time to handle boost-typeof:x64-linux: 8.44 ms
boost-typeof:x64-linux package ABI: 47bdfeb389b7490564ed1bd244aff32b516b1192b05bcbe37864c4dd773f1119
Installing 75/89 boost-detail:x64-linux@1.88.0...
Elapsed time to handle boost-detail:x64-linux: 8.22 ms
boost-detail:x64-linux package ABI: 308560753039799cfb97a39254d9dc1d206df81eb388f3e5a694c9762aee4176
Installing 76/89 boost-function-types:x64-linux@1.88.0...
Elapsed time to handle boost-function-types:x64-linux: 9.08 ms
boost-function-types:x64-linux package ABI: ff08f790540bca49630299dca2cba73c1a6652dbe42eba97fbd5baa7110708ec
Installing 77/89 boost-bind:x64-linux@1.88.0...
Elapsed time to handle boost-bind:x64-linux: 8.34 ms
boost-bind:x64-linux package ABI: 051b46b7d7ce4b836ef349520b216625d6aaac42c9fb0c2f2fc457f8bf9fbe1f
Installing 78/89 boost-function:x64-linux@1.88.0...
Elapsed time to handle boost-function:x64-linux: 8.34 ms
boost-function:x64-linux package ABI: e8129d499440b9ece5eabd8f7f315e3c615ad2edd0c66dfe1e9f7186f4fa4bb0
Installing 79/89 boost-functional:x64-linux@1.88.0...
Elapsed time to handle boost-functional:x64-linux: 8.49 ms
boost-functional:x64-linux package ABI: b49e976239ae7c3a325b879d00b7a99d6f141cc1165ea8c317070c61361e6fcd
Installing 80/89 boost-describe:x64-linux@1.88.0...
Elapsed time to handle boost-describe:x64-linux: 8.31 ms
boost-describe:x64-linux package ABI: d8326c92d5990866eb6f9c3529b14c758965dfba5aa6923aa4f3ca978c733fa0
Installing 81/89 boost-container-hash:x64-linux@1.88.0...
Elapsed time to handle boost-container-hash:x64-linux: 8.64 ms
boost-container-hash:x64-linux package ABI: 01c65a5a30de728d68b2dc8c1bf6968e3699720aace2511fdc2ff7bbf5735118
Installing 82/89 boost-fusion:x64-linux@1.88.0...
Elapsed time to handle boost-fusion:x64-linux: 22.8 ms
boost-fusion:x64-linux package ABI: 9be66bdebee5b12913485477e593f2b49b2ff4ba252d8e1f4d61a6f0b25a8780
Installing 83/89 boost-concept-check:x64-linux@1.88.0...
Elapsed time to handle boost-concept-check:x64-linux: 10 ms
boost-concept-check:x64-linux package ABI: 6c831f9dbea9dcf8a3cd3c94ab1d6818fa56f49d94c9481404f1540dcadb9a09
Installing 84/89 boost-iterator:x64-linux@1.88.0...
Elapsed time to handle boost-iterator:x64-linux: 10.8 ms
boost-iterator:x64-linux package ABI: ae8061812187cb8bf6bab4bd9cb870945417e10767754b2205d339855d3ecdd7
Installing 85/89 boost-integer:x64-linux@1.88.0...
Elapsed time to handle boost-integer:x64-linux: 10.3 ms
boost-integer:x64-linux package ABI: b4adcc232c1becbc20cedfc41b8cb3922508384b947f5748be9048f0d58976da
Installing 86/89 boost-multi-index:x64-linux@1.88.0...
Elapsed time to handle boost-multi-index:x64-linux: 10.4 ms
boost-multi-index:x64-linux package ABI: 7e5c9f244aa537cbc510271a74c4e35d2b6f7b6e7d662ab8a0db46cfe9088a83
Installing 87/89 boost-lambda:x64-linux@1.88.0...
Elapsed time to handle boost-lambda:x64-linux: 9.56 ms
boost-lambda:x64-linux package ABI: 9903610915307712b463edd2e78432a52d3e16b4831ceb2c07bcd3e1efdd2caa
Installing 88/89 boost-bimap:x64-linux@1.88.0...
Elapsed time to handle boost-bimap:x64-linux: 10.9 ms
boost-bimap:x64-linux package ABI: 04a80cbe5f2bf1d879bd9af0de346acde91dafe8e2207794239763347bd5d54b
Installing 89/89 qt-basic-utils[core,qt5]:x64-linux@3.0.0-git...
Elapsed time to handle qt-basic-utils:x64-linux: 12.5 ms
qt-basic-utils:x64-linux package ABI: 28415812d082c8485b51660e9a8ee813386c93b293f5c1096524e07c77a39497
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

All requested installations completed successfully in: 567 ms
-- Running vcpkg install - done
-- QT_VERSION_MAJOR=5
testQtBasicUtils_QT_VERSION=5
-- Found X11: /usr/lib/x86_64-linux-gnu/libX11.so;/usr/lib/x86_64-linux-gnu/libXext.so - /usr/include
-- Looking for module: Qt5::Core Qt5Core in 
-- Looking for module: Qt5::Widgets Qt5Widgets in 
-- Looking for module: Qt5::Xml Qt5Xml in 
-- Looking for module: Qt5::X11Extras Qt5X11Extras in 
-- Processing: /home/john/qt5proj/testQtBasicUtils/Utilities/Testing/CMakeLists.txt
-- QXT_LIBRARIES= Qxt::QxtCore,Qxt::QxtGui
-- 
 Properties for TARGET Qxt::QxtCore:
   Qxt::QxtCore.INTERFACE_INCLUDE_DIRECTORIES = "/home/john/qt5proj/testQtBasicUtils/build/vcpkg_installed/x64-linux/include/QxtCore;/home/john/qt5proj/testQtBasicUtils/build/vcpkg_installed/x64-linux/include"
   Qxt::QxtCore.INTERFACE_LINK_LIBRARIES = "Qt5::Core;Qt5::Gui;Qt5::X11Extras"
   Qxt::QxtCore.LINK_LIBRARIES = <NOTFOUND>
   Qxt::QxtCore.INTERFACE_COMPILE_DEFINITIONS = <NOTFOUND>
   Qxt::QxtCore.LOCATION = "/home/john/qt5proj/testQtBasicUtils/build/vcpkg_installed/x64-linux/debug/lib/libQxtCored.so"
 Properties for TARGET Qxt::QxtGui:
   Qxt::QxtGui.INTERFACE_INCLUDE_DIRECTORIES = "/home/john/qt5proj/testQtBasicUtils/build/vcpkg_installed/x64-linux/include/QxtGui;/home/john/qt5proj/testQtBasicUtils/build/vcpkg_installed/x64-linux/include"
   Qxt::QxtGui.INTERFACE_LINK_LIBRARIES = "Qt5::Core;Qt5::Gui;Qt5::Widgets;Qxt::QxtCore"
   Qxt::QxtGui.LINK_LIBRARIES = <NOTFOUND>
   Qxt::QxtGui.INTERFACE_COMPILE_DEFINITIONS = <NOTFOUND>
   Qxt::QxtGui.LOCATION = "/home/john/qt5proj/testQtBasicUtils/build/vcpkg_installed/x64-linux/debug/lib/libQxtGuid.so"

-- add_definitions(-DQBU_BUILD_DATABASE)
-- Configuring done (15.0s)
-- Generating done (0.0s)
CMake Warning:
  Manually-specified variables were not used by the project:

    CMAKE_TOOLCHAIN_FILE


-- Build files have been written to: /home/john/qt5proj/testQtBasicUtils/build
```

If you don't do that it will attempt to build libqxt, qt-basic-utils and linuxdeployqt with both qt5 and qt6 features enabled.