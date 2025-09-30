Welcome to the testQtBasicUtils wiki!

Notes: 
It seems to build the qt5 feature you need to execute cmake twice. First with VCPKG_MANIFEST_INSTALL=OFF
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


