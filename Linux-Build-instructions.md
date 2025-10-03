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
