## For a minimal lxc ubuntu-25.04 system:
```bash
john@ubuntu01:~/code$ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 25.04
Release:        25.04
Codename:       plucky
```
## I have the following packages installed when testing Qt5:
```bash
john@ubuntu01:~/code$ apt-mark showmanual
adduser
apparmor
apt
apt-utils
autoconf
autoconf-archive
automake
base-files
base-passwd
bash
bash-completion
bind9-dnsutils
bind9-host
bind9-libs
binutils
bison
bsdextrautils
bsdutils
build-essential
busybox-static
ca-certificates
cmake
command-not-found
console-setup
console-setup-linux
coreutils
cpio
cron
cron-daemon-common
curl
dash
dbus
dbus-bin
dbus-daemon
dbus-session-bus-common
dbus-system-bus-common
dbus-user-session
debconf
debconf-i18n
debianutils
dhcpcd-base
diffutils
distro-info
distro-info-data
dmidecode
dmsetup
dosfstools
dpkg
e2fsprogs
ed
eject
ethtool
file
findutils
flex
friendly-recovery
ftp
fuse3
gcc-14-base
gcc-15-base
gdb
gedit
gettext-base
gh
gir1.2-girepository-2.0
gir1.2-glib-2.0
git
gpgv
grep
grml-keyring
groff-base
gzip
hdparm
hostname
ibverbs-providers
inetutils-telnet
info
init
init-system-helpers
install-info
iproute2
iptables
iputils-ping
iputils-tracepath
isc-dhcp-client
iso-codes
kbd
keyboard-configuration
kmod
krb5-locales
less
libacl1
libapparmor1
libapt-pkg7.0
libassuan9
libatomic1
libattr1
libaudit-common
libaudit1
libblkid1
libbpf1
libbsd0
libbz2-1.0
libc-bin
libc6
libcap-ng0
libcap2
libcap2-bin
libcbor0.10
libcom-err2
libcrypt1
libdb5.3t64
libdbus-1-3
libdbus-1-dev
libdebconfclient0
libdevmapper1.02.1
libedit2
libelf1t64
libestr0
libevdev2
libexpat1
libext2fs2t64
libfastjson4
libffi8
libfido2-1
libfontconfig1-dev
libfreetype-dev
libfribidi0
libfuse3-3
libgcc-s1
libgcrypt20
libgdbm6t64
libgirepository-1.0-1
libgl1-mesa-dev
libglib2.0-0t64
libglib2.0-data
libglu1-mesa-dev
libgmp10
libgnutls30t64
libgpg-error-l10n
libgpg-error0
libgpm2
libgssapi-krb5-2
libhogweed6t64
libibverbs1
libicu76
libidn2-0
libip4tc2
libip6tc2
libjansson4
libjemalloc2
libjson-c5
libk5crypto3
libkeyutils1
libkmod2
libkrb5-3
libkrb5support0
liblmdb0
liblocale-gettext-perl
liblsof0
liblz4-1
liblzma5
libmagic-mgc
libmagic1t64
libmaxminddb0
libmd0
libmnl0
libmount1
libncurses6
libncursesw6
libnetfilter-conntrack3
libnetplan1
libnettle8t64
libnewt0.52
libnfnetlink0
libnftables1
libnftnl11
libnghttp2-14
libnl-3-200
libnl-route-3-200
libnpth0t64
libnsl2
libnss-systemd
libntfs-3g89t64
libnuma1
libp11-kit0
libpam-cap
libpam-modules
libpam-modules-bin
libpam-runtime
libpam-systemd
libpam0g
libparted2t64
libpcap0.8t64
libpci3
libpcre2-8-0
libpipeline1
libpng16-16t64
libpopt0
libproc2-0
libpsl5t64
libpython3-stdlib
libpython3.13-minimal
libpython3.13-stdlib
libreadline8t64
libsasl2-2
libsasl2-modules-db
libseccomp2
libselinux1
libsemanage-common
libsemanage2
libsensors-config
libsensors5
libsepol2
libslang2
libsmartcols1
libsqlite3-0
libss2
libssl3t64
libstdc++6
libsystemd-shared
libsystemd0
libtasn1-6
libtext-charwidth-perl
libtext-iconv-perl
libtext-wrapi18n-perl
libtinfo6
libtirpc-common
libtirpc3t64
libtool
libtraceevent1
libtraceevent1-plugin
libtracefs1
libuchardet0
libudev1
libunistring5
libunwind8
liburcu8t64
libusb-1.0-0
libuuid1
libuv1t64
libwrap0
libx11-6
libx11-data
libx11-dev
libx11-xcb-dev
libxau6
libxcb-composite0-dev
libxcb-cursor-dev
libxcb-cursor0
libxcb-damage0-dev
libxcb-dpms0-dev
libxcb-dri2-0-dev
libxcb-dri3-dev
libxcb-errors-dev
libxcb-ewmh-dev
libxcb-glx0-dev
libxcb-icccm4-dev
libxcb-image0-dev
libxcb-imdkit-dev
libxcb-keysyms1-dev
libxcb-present-dev
libxcb-randr0-dev
libxcb-record0-dev
libxcb-render-util0-dev
libxcb-render0
libxcb-render0-dev
libxcb-res0-dev
libxcb-screensaver0-dev
libxcb-shape0-dev
libxcb-shm0-dev
libxcb-sync-dev
libxcb-util-dev
libxcb-util0-dev
libxcb-xf86dri0-dev
libxcb-xfixes0-dev
libxcb-xinerama0-dev
libxcb-xinput-dev
libxcb-xkb-dev
libxcb-xrm-dev
libxcb-xtest0-dev
libxcb-xv0-dev
libxcb-xvmc0-dev
libxcb1
libxcb1-dev
libxdmcp6
libxext-dev
libxext6
libxi-dev
libxkbcommon-dev
libxkbcommon-x11-dev
libxkbcommon0
libxml2
libxmuu1
libxrender-dev
libxtables12
libxtst-dev
libxxhash0
libyaml-0-2
libzstd1
locales
login
login.defs
logrotate
logsave
lsb-release
lshw
lsof
man-db
manpages
mawk
media-types
mount
mtr-tiny
nano
ncurses-base
ncurses-bin
netbase
netcat-openbsd
netplan-generator
netplan.io
networkd-dispatcher
nftables
ninja-build
ntfs-3g
numactl
openssh-client
openssh-server
openssh-sftp-server
openssl
openssl-provider-legacy
parted
passwd
pci.ids
pciutils
perl
perl-base
pkg-config
postfix
procps
psmisc
publicsuffix
python-apt-common
python3
python3-apt
python3-cffi-backend
python3-commandnotfound
python3-dbus
python3-distro-info
python3-distupgrade
python3-gdbm
python3-gi
python3-jinja2
python3-markdown-it
python3-mdurl
python3-minimal
python3-netifaces
python3-netplan
python3-pygments
python3-rich
python3-update-manager
python3-yaml
python3.13
python3.13-gdbm
python3.13-minimal
readline-common
rsync
rsyslog
screen
sed
sensible-utils
shared-mime-info
ssh
strace
sudo
sysstat
systemd
systemd-hwe-hwdb
systemd-resolved
systemd-sysv
systemd-timesyncd
sysvinit-utils
tar
tcpdump
time
tnftp
trace-cmd
tzdata
ubuntu-keyring
ubuntu-minimal
ubuntu-pro-client
ubuntu-pro-client-l10n
ubuntu-release-upgrader-core
ubuntu-standard
ucf
udev
ufw
unzip
update-manager-core
usb.ids
usbutils
util-linux
uuid-runtime
valgrind
vim-common
vim-tiny
wget
whiptail
x11-apps
xauth
xdg-user-dirs
xkb-data
xxd
xz-utils
zip
zlib1g
john@ubuntu01:~/code$
```

Some of these packages may not be necessary. I am generating the list after using the system several times for testing a few repositories I have on GitHub.

## Now install the dependencies: 

One way to ensure these packages are installed on Ubuntu is to save this into a text file. I called it **minimal_packages.txt** and put it on my home folder.

Then I executed this command:
```bash
john@ubuntu02:~$ sudo apt install $(cat minimal_packages.txt)
[sudo] password for john:
adduser is already the newest version (3.137ubuntu2).
apparmor is already the newest version (4.1.0~beta5-0ubuntu14.2).
apt is already the newest version (3.0.0).
apt-utils is already the newest version (3.0.0).
base-files is already the newest version (13.6ubuntu2).
base-passwd is already the newest version (3.6.6).
bash is already the newest version (5.2.37-1.1ubuntu1).
bash-completion is already the newest version (1:2.16.0-7).
bind9-dnsutils is already the newest version (1:9.20.11-0ubuntu0.1).
bind9-host is already the newest version (1:9.20.11-0ubuntu0.1).
bind9-libs is already the newest version (1:9.20.11-0ubuntu0.1).
bsdextrautils is already the newest version (2.40.2-14ubuntu1.1).
bsdutils is already the newest version (1:2.40.2-14ubuntu1.1).
busybox-static is already the newest version (1:1.37.0-4ubuntu1).
ca-certificates is already the newest version (20241223).
command-not-found is already the newest version (23.04.0).
console-setup is already the newest version (1.226ubuntu3).
console-setup-linux is already the newest version (1.226ubuntu3).
coreutils is already the newest version (9.5-1ubuntu1.25.04.2).
cpio is already the newest version (2.15+dfsg-2).
cron is already the newest version (3.0pl1-194ubuntu1).
cron-daemon-common is already the newest version (3.0pl1-194ubuntu1).
dash is already the newest version (0.5.12-12ubuntu1).
dbus is already the newest version (1.16.2-2ubuntu1).
dbus-bin is already the newest version (1.16.2-2ubuntu1).
dbus-daemon is already the newest version (1.16.2-2ubuntu1).
dbus-session-bus-common is already the newest version (1.16.2-2ubuntu1).
dbus-system-bus-common is already the newest version (1.16.2-2ubuntu1).
dbus-user-session is already the newest version (1.16.2-2ubuntu1).
debconf is already the newest version (1.5.87ubuntu1).
debconf-i18n is already the newest version (1.5.87ubuntu1).
debianutils is already the newest version (5.21).
dhcpcd-base is already the newest version (1:10.1.0-8).
diffutils is already the newest version (1:3.10-3).
distro-info is already the newest version (1.13).
distro-info-data is already the newest version (0.63ubuntu0.1).
dmidecode is already the newest version (3.6-2).
dmsetup is already the newest version (2:1.02.201-1ubuntu1).
dosfstools is already the newest version (4.2-1.2).
dpkg is already the newest version (1.22.18ubuntu2.2).
e2fsprogs is already the newest version (1.47.2-1ubuntu1).
ed is already the newest version (1.21-1).
eject is already the newest version (2.40.2-14ubuntu1.1).
ethtool is already the newest version (1:6.11-1).
file is already the newest version (1:5.45-3build1).
findutils is already the newest version (4.10.0-3).
friendly-recovery is already the newest version (0.2.42).
ftp is already the newest version (20230507-2build3).
fuse3 is already the newest version (3.14.0-10).
gcc-14-base is already the newest version (14.2.0-19ubuntu2).
gcc-15-base is already the newest version (15-20250404-0ubuntu1).
gettext-base is already the newest version (0.23.1-1).
gir1.2-girepository-2.0 is already the newest version (1.84.0-1).
gir1.2-glib-2.0 is already the newest version (2.84.1-1ubuntu0.1).
gpgv is already the newest version (2.4.4-2ubuntu23.1).
grep is already the newest version (3.11-4build1).
grml-keyring is already the newest version (2025.03.10).
groff-base is already the newest version (1.23.0-7).
gzip is already the newest version (1.13-1ubuntu3).
hdparm is already the newest version (9.65+ds-1.1).
hostname is already the newest version (3.25).
ibverbs-providers is already the newest version (56.0-4ubuntu1).
inetutils-telnet is already the newest version (2:2.5-6ubuntu1).
info is already the newest version (7.1.1-1).
init is already the newest version (1.68).
init-system-helpers is already the newest version (1.68).
install-info is already the newest version (7.1.1-1).
iproute2 is already the newest version (6.14.0-1ubuntu1).
iptables is already the newest version (1.8.11-2ubuntu1).
iputils-ping is already the newest version (3:20240905-1ubuntu1.1).
iputils-tracepath is already the newest version (3:20240905-1ubuntu1.1).
isc-dhcp-client is already the newest version (4.4.3-P1-4ubuntu2).
iso-codes is already the newest version (4.17.0-1).
kbd is already the newest version (2.7.1-2ubuntu1).
keyboard-configuration is already the newest version (1.226ubuntu3).
kmod is already the newest version (33+20240816-2ubuntu1).
krb5-locales is already the newest version (1.21.3-4ubuntu2).
less is already the newest version (643-1).
libacl1 is already the newest version (2.3.2-2).
libapparmor1 is already the newest version (4.1.0~beta5-0ubuntu14.2).
libapt-pkg7.0 is already the newest version (3.0.0).
libassuan9 is already the newest version (3.0.2-2).
libatomic1 is already the newest version (15-20250404-0ubuntu1).
libattr1 is already the newest version (1:2.5.2-3).
libaudit-common is already the newest version (1:4.0.2-2ubuntu2).
libaudit1 is already the newest version (1:4.0.2-2ubuntu2).
libblkid1 is already the newest version (2.40.2-14ubuntu1.1).
libbpf1 is already the newest version (1:1.5.0-2).
libbsd0 is already the newest version (0.12.2-2).
libbz2-1.0 is already the newest version (1.0.8-6).
libc-bin is already the newest version (2.41-6ubuntu1.2).
libc6 is already the newest version (2.41-6ubuntu1.2).
libcap-ng0 is already the newest version (0.8.5-4build1).
libcap2 is already the newest version (1:2.73-4ubuntu1).
libcap2-bin is already the newest version (1:2.73-4ubuntu1).
libcbor0.10 is already the newest version (0.10.2-2ubuntu1).
libcom-err2 is already the newest version (1.47.2-1ubuntu1).
libcrypt1 is already the newest version (1:4.4.38-1).
libdb5.3t64 is already the newest version (5.3.28+dfsg2-9).
libdbus-1-3 is already the newest version (1.16.2-2ubuntu1).
libdebconfclient0 is already the newest version (0.277ubuntu1).
libdevmapper1.02.1 is already the newest version (2:1.02.201-1ubuntu1).
libedit2 is already the newest version (3.1-20250104-1).
libelf1t64 is already the newest version (0.192-4ubuntu1).
libestr0 is already the newest version (0.1.11-2).
libevdev2 is already the newest version (1.13.3+dfsg-1).
libexpat1 is already the newest version (2.7.1-1).
libext2fs2t64 is already the newest version (1.47.2-1ubuntu1).
libfastjson4 is already the newest version (1.2304.0-2).
libffi8 is already the newest version (3.4.7-1).
libfido2-1 is already the newest version (1.15.0-1).
libfribidi0 is already the newest version (1.0.16-1).
libfuse3-3 is already the newest version (3.14.0-10).
libgcc-s1 is already the newest version (15-20250404-0ubuntu1).
libgcrypt20 is already the newest version (1.11.0-6ubuntu1).
libgdbm6t64 is already the newest version (1.24-2).
libgirepository-1.0-1 is already the newest version (1.84.0-1).
libglib2.0-0t64 is already the newest version (2.84.1-1ubuntu0.1).
libglib2.0-data is already the newest version (2.84.1-1ubuntu0.1).
libgmp10 is already the newest version (2:6.3.0+dfsg-3ubuntu1).
libgnutls30t64 is already the newest version (3.8.9-2ubuntu3.1).
libgpg-error-l10n is already the newest version (1.51-3).
libgpg-error0 is already the newest version (1.51-3).
libgpm2 is already the newest version (1.20.7-11).
libgssapi-krb5-2 is already the newest version (1.21.3-4ubuntu2).
libhogweed6t64 is already the newest version (3.10.1-1).
libibverbs1 is already the newest version (56.0-4ubuntu1).
libicu76 is already the newest version (76.1-1ubuntu2).
libidn2-0 is already the newest version (2.3.8-2).
libip4tc2 is already the newest version (1.8.11-2ubuntu1).
libip6tc2 is already the newest version (1.8.11-2ubuntu1).
libjansson4 is already the newest version (2.14-2build2).
libjemalloc2 is already the newest version (5.3.0-3).
libjson-c5 is already the newest version (0.18+ds-1).
libk5crypto3 is already the newest version (1.21.3-4ubuntu2).
libkeyutils1 is already the newest version (1.6.3-4ubuntu2).
libkmod2 is already the newest version (33+20240816-2ubuntu1).
libkrb5-3 is already the newest version (1.21.3-4ubuntu2).
libkrb5support0 is already the newest version (1.21.3-4ubuntu2).
liblmdb0 is already the newest version (0.9.31-1build1).
liblocale-gettext-perl is already the newest version (1.07-7build1).
liblsof0 is already the newest version (4.99.4+dfsg-2).
liblz4-1 is already the newest version (1.10.0-4).
liblzma5 is already the newest version (5.6.4-1ubuntu1).
libmagic-mgc is already the newest version (1:5.45-3build1).
libmagic1t64 is already the newest version (1:5.45-3build1).
libmaxminddb0 is already the newest version (1.12.2-1).
libmd0 is already the newest version (1.1.0-2build2).
libmnl0 is already the newest version (1.0.5-3).
libmount1 is already the newest version (2.40.2-14ubuntu1.1).
libncurses6 is already the newest version (6.5+20250216-2).
libncursesw6 is already the newest version (6.5+20250216-2).
libnetfilter-conntrack3 is already the newest version (1.1.0-1).
libnetplan1 is already the newest version (1.1.2-2ubuntu1.1).
libnettle8t64 is already the newest version (3.10.1-1).
libnewt0.52 is already the newest version (0.52.24-4ubuntu2).
libnfnetlink0 is already the newest version (1.0.2-3).
libnftables1 is already the newest version (1.1.1-1build1).
libnftnl11 is already the newest version (1.2.8-1).
libnghttp2-14 is already the newest version (1.64.0-1ubuntu1).
libnl-3-200 is already the newest version (3.7.0-2).
libnl-route-3-200 is already the newest version (3.7.0-2).
libnpth0t64 is already the newest version (1.8-2).
libnsl2 is already the newest version (1.3.0-3build3).
libnss-systemd is already the newest version (257.4-1ubuntu3.2).
libntfs-3g89t64 is already the newest version (1:2022.10.3-5).
libnuma1 is already the newest version (2.0.18-1build1).
libp11-kit0 is already the newest version (0.25.5-2ubuntu3).
libpam-cap is already the newest version (1:2.73-4ubuntu1).
libpam-modules is already the newest version (1.5.3-7ubuntu4.4).
libpam-modules-bin is already the newest version (1.5.3-7ubuntu4.4).
libpam-runtime is already the newest version (1.5.3-7ubuntu4.4).
libpam-systemd is already the newest version (257.4-1ubuntu3.2).
libpam0g is already the newest version (1.5.3-7ubuntu4.4).
libparted2t64 is already the newest version (3.6-5).
libpcap0.8t64 is already the newest version (1.10.5-2ubuntu1).
libpci3 is already the newest version (1:3.13.0-2).
libpcre2-8-0 is already the newest version (10.45-1ubuntu0.1).
libpipeline1 is already the newest version (1.5.8-1).
libpng16-16t64 is already the newest version (1.6.47-1.1).
libpopt0 is already the newest version (1.19+dfsg-2).
libproc2-0 is already the newest version (2:4.0.4-7ubuntu1).
libpsl5t64 is already the newest version (0.21.2-1.1build1).
libpython3-stdlib is already the newest version (3.13.3-1).
libpython3.13-minimal is already the newest version (3.13.3-1ubuntu0.3).
libpython3.13-stdlib is already the newest version (3.13.3-1ubuntu0.3).
libreadline8t64 is already the newest version (8.2-6).
libsasl2-2 is already the newest version (2.1.28+dfsg1-9).
libsasl2-modules-db is already the newest version (2.1.28+dfsg1-9).
libseccomp2 is already the newest version (2.5.5-1ubuntu6).
libselinux1 is already the newest version (3.7-3ubuntu3).
libsemanage-common is already the newest version (3.7-2.1build1).
libsemanage2 is already the newest version (3.7-2.1build1).
libsensors-config is already the newest version (1:3.6.0-10).
libsensors5 is already the newest version (1:3.6.0-10).
libsepol2 is already the newest version (3.7-1).
libslang2 is already the newest version (2.3.3-5).
libsmartcols1 is already the newest version (2.40.2-14ubuntu1.1).
libsqlite3-0 is already the newest version (3.46.1-3ubuntu0.3).
libss2 is already the newest version (1.47.2-1ubuntu1).
libssl3t64 is already the newest version (3.4.1-1ubuntu4).
libstdc++6 is already the newest version (15-20250404-0ubuntu1).
libsystemd-shared is already the newest version (257.4-1ubuntu3.2).
libsystemd0 is already the newest version (257.4-1ubuntu3.2).
libtasn1-6 is already the newest version (4.20.0-2).
libtext-charwidth-perl is already the newest version (0.04-11build4).
libtext-iconv-perl is already the newest version (1.7-8build4).
libtext-wrapi18n-perl is already the newest version (0.06-10).
libtinfo6 is already the newest version (6.5+20250216-2).
libtirpc-common is already the newest version (1.3.4+ds-1.3).
libtirpc3t64 is already the newest version (1.3.4+ds-1.3).
libtraceevent1 is already the newest version (1:1.8.4-2).
libtraceevent1-plugin is already the newest version (1:1.8.4-2).
libtracefs1 is already the newest version (1.8.0-1ubuntu1).
libuchardet0 is already the newest version (0.0.8-1build1).
libudev1 is already the newest version (257.4-1ubuntu3.2).
libunistring5 is already the newest version (1.3-1).
libunwind8 is already the newest version (1.6.2-3.1).
liburcu8t64 is already the newest version (0.15.1-1).
libusb-1.0-0 is already the newest version (2:1.0.27-2).
libuuid1 is already the newest version (2.40.2-14ubuntu1.1).
libuv1t64 is already the newest version (1.50.0-2ubuntu1).
libwrap0 is already the newest version (7.6.q-36).
libx11-6 is already the newest version (2:1.8.10-2).
libx11-data is already the newest version (2:1.8.10-2).
libxau6 is already the newest version (1:1.0.11-1).
libxcb1 is already the newest version (1.17.0-2).
libxdmcp6 is already the newest version (1:1.1.5-1).
libxext6 is already the newest version (2:1.3.4-1build2).
libxkbcommon0 is already the newest version (1.7.0-2).
libxml2 is already the newest version (2.12.7+dfsg+really2.9.14-0.4ubuntu0.3).
libxmuu1 is already the newest version (2:1.1.3-3build2).
libxtables12 is already the newest version (1.8.11-2ubuntu1).
libxxhash0 is already the newest version (0.8.3-2).
libyaml-0-2 is already the newest version (0.2.5-2).
libzstd1 is already the newest version (1.5.6+dfsg-2).
locales is already the newest version (2.41-6ubuntu1.2).
login is already the newest version (1:4.16.0-2+really2.40.2-14ubuntu1.1).
login.defs is already the newest version (1:4.16.0-7ubuntu1).
logrotate is already the newest version (3.22.0-1).
logsave is already the newest version (1.47.2-1ubuntu1).
lsb-release is already the newest version (12.1-1).
lshw is already the newest version (02.19.git.2021.06.19.996aaad9c7-2.1ubuntu1).
lsof is already the newest version (4.99.4+dfsg-2).
man-db is already the newest version (2.13.0-1).
manpages is already the newest version (6.9.1-1).
mawk is already the newest version (1.3.4.20250131-1).
media-types is already the newest version (13.0.0).
mount is already the newest version (2.40.2-14ubuntu1.1).
mtr-tiny is already the newest version (0.95-1.1ubuntu1).
nano is already the newest version (8.3-1).
ncurses-base is already the newest version (6.5+20250216-2).
ncurses-bin is already the newest version (6.5+20250216-2).
netbase is already the newest version (6.4).
netcat-openbsd is already the newest version (1.228-1).
netplan-generator is already the newest version (1.1.2-2ubuntu1.1).
netplan.io is already the newest version (1.1.2-2ubuntu1.1).
networkd-dispatcher is already the newest version (2.2.4-1.1).
nftables is already the newest version (1.1.1-1build1).
ntfs-3g is already the newest version (1:2022.10.3-5).
numactl is already the newest version (2.0.18-1build1).
openssh-client is already the newest version (1:9.9p1-3ubuntu3.2).
openssh-server is already the newest version (1:9.9p1-3ubuntu3.2).
openssh-sftp-server is already the newest version (1:9.9p1-3ubuntu3.2).
openssl is already the newest version (3.4.1-1ubuntu4).
openssl-provider-legacy is already the newest version (3.4.1-1ubuntu4).
parted is already the newest version (3.6-5).
passwd is already the newest version (1:4.16.0-7ubuntu1).
pci.ids is already the newest version (0.0~2025.03.09-1).
pciutils is already the newest version (1:3.13.0-2).
perl-base is already the newest version (5.40.1-2ubuntu0.2).
postfix is already the newest version (3.9.1-10ubuntu1).
procps is already the newest version (2:4.0.4-7ubuntu1).
psmisc is already the newest version (23.7-2).
publicsuffix is already the newest version (20250108.1153-0.1).
python-apt-common is already the newest version (3.0.0).
python3 is already the newest version (3.13.3-1).
python3-apt is already the newest version (3.0.0).
python3-cffi-backend is already the newest version (1.17.1-2build2).
python3-commandnotfound is already the newest version (23.04.0).
python3-dbus is already the newest version (1.3.2-5build5).
python3-distro-info is already the newest version (1.13).
python3-distupgrade is already the newest version (1:25.04.18).
python3-gdbm is already the newest version (3.13.3-1).
python3-gi is already the newest version (3.50.0-4build1).
python3-markdown-it is already the newest version (3.0.0-2).
python3-mdurl is already the newest version (0.1.2-1).
python3-minimal is already the newest version (3.13.3-1).
python3-netifaces is already the newest version (0.11.0-2build5).
python3-netplan is already the newest version (1.1.2-2ubuntu1.1).
python3-pygments is already the newest version (2.18.0+dfsg-2).
python3-rich is already the newest version (13.9.4-1).
python3-update-manager is already the newest version (1:25.04.5).
python3-yaml is already the newest version (6.0.2-1build2).
python3.13 is already the newest version (3.13.3-1ubuntu0.3).
python3.13-gdbm is already the newest version (3.13.3-1ubuntu0.3).
python3.13-minimal is already the newest version (3.13.3-1ubuntu0.3).
readline-common is already the newest version (8.2-6).
rsync is already the newest version (3.4.1+ds1-3).
rsyslog is already the newest version (8.2412.0-2ubuntu2).
sed is already the newest version (4.9-2build1).
sensible-utils is already the newest version (0.0.24).
shared-mime-info is already the newest version (2.4-5build1).
ssh is already the newest version (1:9.9p1-3ubuntu3.2).
strace is already the newest version (6.14-0ubuntu1).
sudo is already the newest version (1.9.16p2-1ubuntu1.1).
sysstat is already the newest version (12.7.5-2ubuntu1).
systemd is already the newest version (257.4-1ubuntu3.2).
systemd-hwe-hwdb is already the newest version (257.4.2).
systemd-resolved is already the newest version (257.4-1ubuntu3.2).
systemd-sysv is already the newest version (257.4-1ubuntu3.2).
systemd-timesyncd is already the newest version (257.4-1ubuntu3.2).
sysvinit-utils is already the newest version (3.14-1ubuntu1).
tar is already the newest version (1.35+dfsg-3.1).
tcpdump is already the newest version (4.99.4-3ubuntu4).
time is already the newest version (1.9-0.2build1).
tnftp is already the newest version (20230507-2build3).
trace-cmd is already the newest version (3.2-1ubuntu2).
tzdata is already the newest version (2025b-1ubuntu1.1).
ubuntu-keyring is already the newest version (2023.11.28.1).
ubuntu-minimal is already the newest version (1.549).
ubuntu-pro-client is already the newest version (36ubuntu0~25.04).
ubuntu-pro-client-l10n is already the newest version (36ubuntu0~25.04).
ubuntu-release-upgrader-core is already the newest version (1:25.04.18).
ubuntu-standard is already the newest version (1.549).
ucf is already the newest version (3.0050).
udev is already the newest version (257.4-1ubuntu3.2).
ufw is already the newest version (0.36.2-9).
update-manager-core is already the newest version (1:25.04.5).
usb.ids is already the newest version (2025.01.14-1).
usbutils is already the newest version (1:018-1).
util-linux is already the newest version (2.40.2-14ubuntu1.1).
uuid-runtime is already the newest version (2.40.2-14ubuntu1.1).
vim-common is already the newest version (2:9.1.0967-1ubuntu4.1).
vim-tiny is already the newest version (2:9.1.0967-1ubuntu4.1).
wget is already the newest version (1.24.5-2ubuntu1).
whiptail is already the newest version (0.52.24-4ubuntu2).
xauth is already the newest version (1:1.1.2-1.1).
xdg-user-dirs is already the newest version (0.18-2).
xkb-data is already the newest version (2.42-1ubuntu1).
xxd is already the newest version (2:9.1.0967-1ubuntu4.1).
xz-utils is already the newest version (5.6.4-1ubuntu1).
zlib1g is already the newest version (1:1.3.dfsg+really1.3.1-1ubuntu1).
Installing:
  autoconf          flex                libgl1-mesa-dev        libxcb-damage0-dev  libxcb-image0-dev        libxcb-render0-dev       libxcb-xf86dri0-dev   libxcb-xvmc0-dev      ninja-build     zip
  autoconf-archive  gdb                 libglu1-mesa-dev       libxcb-dpms0-dev    libxcb-imdkit-dev        libxcb-res0-dev          libxcb-xfixes0-dev    libxcb1-dev           perl
  automake          gedit               libtool                libxcb-dri2-0-dev   libxcb-keysyms1-dev      libxcb-screensaver0-dev  libxcb-xinerama0-dev  libxext-dev           pkg-config
  binutils          gh                  libx11-dev             libxcb-dri3-dev     libxcb-present-dev       libxcb-shape0-dev        libxcb-xinput-dev     libxi-dev             python3-jinja2
  bison             git                 libx11-xcb-dev         libxcb-errors-dev   libxcb-randr0-dev        libxcb-shm0-dev          libxcb-xkb-dev        libxkbcommon-dev      screen
  build-essential   libdbus-1-dev       libxcb-composite0-dev  libxcb-ewmh-dev     libxcb-record0-dev       libxcb-sync-dev          libxcb-xrm-dev        libxkbcommon-x11-dev  unzip
  cmake             libfontconfig1-dev  libxcb-cursor-dev      libxcb-glx0-dev     libxcb-render-util0-dev  libxcb-util-dev          libxcb-xtest0-dev     libxrender-dev        valgrind
  curl              libfreetype-dev     libxcb-cursor0         libxcb-icccm4-dev   libxcb-render0           libxcb-util0-dev         libxcb-xv0-dev        libxtst-dev           x11-apps

Installing dependencies:
  adwaita-icon-theme         gtk-update-icon-cache         libepoxy0                          libice6                     libsm6                          libxcb-xfixes0
  alsa-topology-conf         hicolor-icon-theme            liberror-perl                      libiec61883-0               libsndfile1                     libxcb-xinerama0
  alsa-ucm-conf              hunspell-en-us                libexif12                          libipt2                     libsoup-3.0-0                   libxcb-xinput0
  aspell                     keyboxd                       libexpat1-dev                      libisl23                    libsoup-3.0-common              libxcb-xkb1
  aspell-en                  libaa1                        libfakeroot                        libitm1                     libsource-highlight-common      libxcb-xrm0
  at-spi2-common             libabsl20230802               libfile-fcntllock-perl             libjavascriptcoregtk-4.1-0  libsource-highlight4t64         libxcb-xtest0
  at-spi2-core               libadwaita-1-0                libfl-dev                          libjbig0                    libspa-0.2-modules              libxcb-xv0
  autotools-dev              libalgorithm-diff-perl        libfl2                             libjpeg-turbo8              libspeex1                       libxcb-xvmc0
  binutils-common            libalgorithm-diff-xs-perl     libflac14                          libjpeg8                    libssh2-1t64                    libxcomposite1
  binutils-x86-64-linux-gnu  libalgorithm-merge-perl       libfontconfig-dev                  libjson-glib-1.0-0          libstdc++-14-dev                libxcursor1
  bubblewrap                 libappstream5                 libfontconfig1                     libjson-glib-1.0-common     libstemmer0d                    libxdamage1
  bzip2                      libarchive13t64               libfreetype6                       libjsoncpp26                libsystemd-dev                  libxdmcp-dev
  bzip2-doc                  libasan8                      libgbm1                            libjxl0.11                  libtag2                         libxfixes-dev
  cmake-data                 libasound2-data               libgcc-14-dev                      libksba8                    libtepl-common                  libxfixes3
  cpdb-backend-cups          libasound2t64                 libgdbm-compat4t64                 liblcms2-2                  libthai-data                    libxft2
  cpp                        libaspell15                   libgdk-pixbuf-2.0-0                libldap-common              libthai0                        libxi6
  cpp-14                     libasyncns0                   libgdk-pixbuf2.0-bin               libldap2                    libtheora0                      libxinerama1
  cpp-14-x86-64-linux-gnu    libatk-bridge2.0-0t64         libgdk-pixbuf2.0-common            liblerc4                    libtheoradec1                   libxkbcommon-x11-0
  cpp-x86-64-linux-gnu       libatk1.0-0t64                libgedit-amtk-5-0                  libllvm20                   libtheoraenc1                   libxkbfile1
  dconf-gsettings-backend    libatspi2.0-0t64              libgedit-amtk-5-common             liblsan0                    libtiff6                        libxmlb2
  dconf-service              libavahi-client3              libgedit-gfls-1-0                  libltdl-dev                 libtsan2                        libxmu6
  dictionaries-common        libavahi-common-data          libgedit-gfls-common               libltdl7                    libtwolame0                     libxpm4
  dirmngr                    libavahi-common3              libgedit-gtksourceview-300-3       liblzo2-2                   libubsan1                       libxrandr2
  docbook-xml                libavc1394-0                  libgedit-gtksourceview-300-common  libmanette-0.2-0            libv4l-0t64                     libxrender1
  dpkg-dev                   libbabeltrace1                libgedit-tepl-6-2                  libmp3lame0                 libv4lconvert0t64               libxshmfence1
  emacsen-common             libbinutils                   libgl-dev                          libmpc3                     libvisual-0.4-0                 libxslt1.1
  enchant-2                  libbrotli-dev                 libgl1                             libmpfr6                    libvorbis0a                     libxt6t64
  fakeroot                   libbrotli1                    libgl1-mesa-dri                    libmpg123-0t64              libvorbisenc2                   libxtst6
  fontconfig                 libbz2-dev                    libgles-dev                        libnspr4                    libvpx9                         libxv1
  fontconfig-config          libc-dev-bin                  libgles1                           libnss3                     libvulkan1                      libxxf86vm1
  fonts-dejavu-core          libc6-dbg                     libgles2                           libogg0                     libwavpack1                     libyelp0
  fonts-dejavu-mono          libc6-dev                     libglu1-mesa                       libopengl-dev               libwayland-client0              linux-libc-dev
  g++                        libcaca0                      libglvnd-core-dev                  libopengl0                  libwayland-cursor0              lto-disabled-list
  g++-14                     libcairo-gobject2             libglvnd-dev                       libopenjp2-7                libwayland-egl1                 m4
  g++-14-x86-64-linux-gnu    libcairo-script-interpreter2  libglvnd0                          libopus0                    libwayland-server0              make
  g++-x86-64-linux-gnu       libcairo2                     libglx-dev                         liborc-0.4-0t64             libwebkit2gtk-4.1-0             manpages-dev
  gcc                        libcap-dev                    libglx-mesa0                       libpango-1.0-0              libwebp7                        mesa-libgallium
  gcc-14                     libcc1-0                      libglx0                            libpangocairo-1.0-0         libwebpdemux2                   mesa-vulkan-drivers
  gcc-14-x86-64-linux-gnu    libcdparanoia0                libgomp1                           libpangoft2-1.0-0           libwebpmux3                     patch
  gcc-x86-64-linux-gnu       libcolord2                    libgpgme11t64                      libpangoxft-1.0-0           libwebrtc-audio-processing-1-3  perl-modules-5.40
  gedit-common               libcpdb-frontend2t64          libgpgmepp6t64                     libpciaccess0               libwoff1                        pinentry-curses
  gir1.2-amtk-5              libcpdb2t64                   libgprofng0                        libpeas-1.0-0               libx11-xcb1                     pkgconf
  gir1.2-atk-1.0             libcrypt-dev                  libgraphene-1.0-0                  libpeas-common              libxau-dev                      pkgconf-bin
  gir1.2-freedesktop         libctf-nobfd0                 libgraphite2-3                     libperl5.40                 libxaw7                         poppler-data
  gir1.2-gdkpixbuf-2.0       libctf0                       libgspell-1-3                      libpipewire-0.3-0t64        libxcb-composite0               python-babel-localedata
  gir1.2-gtk-3.0             libcups2t64                   libgspell-1-common                 libpipewire-0.3-common      libxcb-damage0                  python3-babel
  gir1.2-gtksource-300       libcupsfilters2-common        libgstreamer-gl1.0-0               libpixman-1-0               libxcb-dpms0                    python3-distro
  gir1.2-harfbuzz-0.0        libcupsfilters2t64            libgstreamer-plugins-base1.0-0     libpkgconf3                 libxcb-dri2-0                   python3-markupsafe
  gir1.2-pango-1.0           libcurl3t64-gnutls            libgstreamer-plugins-good1.0-0     libpng-dev                  libxcb-dri3-0                   rpcsvc-proto
  gir1.2-tepl-6              libcurl4t64                   libgstreamer1.0-0                  libpng-tools                libxcb-errors0                  sgml-base
  git-man                    libdatrie1                    libgtk-3-0t64                      libpoppler-cpp2             libxcb-ewmh2                    sgml-data
  glib-networking            libdconf1                     libgtk-3-bin                       libpoppler147               libxcb-glx0                     uuid-dev
  glib-networking-common     libdebuginfod-common          libgtk-3-common                    libproxy1v5                 libxcb-icccm4                   x11-common
  glib-networking-services   libdebuginfod1t64             libgtk-4-1                         libpulse0                   libxcb-image0                   x11proto-dev
  gnupg                      libdeflate0                   libgtk-4-bin                       libpython3.13               libxcb-imdkit1                  xbitmaps
  gnupg-l10n                 libdpkg-perl                  libgtk-4-common                    libqpdf30                   libxcb-keysyms1                 xdg-dbus-proxy
  gnupg-utils                libdrm-amdgpu1                libgtk-4-media-gstreamer           libquadmath0                libxcb-present0                 xdg-desktop-portal
  gpg                        libdrm-common                 libgudev-1.0-0                     libraw1394-11               libxcb-randr0                   xdg-desktop-portal-gtk
  gpg-agent                  libdrm-intel1                 libhandy-1-0                       librhash1                   libxcb-record0                  xml-core
  gpg-wks-client             libdrm2                       libharfbuzz-gobject0               librsvg2-2                  libxcb-render-util0             xorg-sgml-doctools
  gpgconf                    libduktape207                 libharfbuzz-icu0                   librsvg2-common             libxcb-res0                     xtrans-dev
  gpgsm                      libdv4t64                     libharfbuzz-subset0                librtmp1                    libxcb-screensaver0             yelp
  gsettings-desktop-schemas  libdw1t64                     libharfbuzz0b                      libsecret-1-0               libxcb-shape0                   yelp-xsl
  gstreamer1.0-gl            libegl-dev                    libhunspell-1.7-0                  libsecret-common            libxcb-shm0                     zenity
  gstreamer1.0-plugins-base  libegl-mesa0                  libhwasan0                         libsframe1                  libxcb-sync1                    zenity-common
  gstreamer1.0-plugins-good  libegl1                       libhwy1t64                         libsharpyuv0                libxcb-util1                    zlib1g-dev
  gstreamer1.0-x             libenchant-2-2                libhyphen0                         libshout3                   libxcb-xf86dri0

Suggested packages:
  adwaita-icon-theme-legacy  cpp-14-doc        gcc-14-multilib       gpg-wks-server           oss-compat             | fortran95-compiler          pinentry-doc            sgml-base-doc
  aspell-doc                 wordlist          gdb-x86-64-linux-gnu  scdaemon                 libenchant-2-voikko    gcj-jdk                       poppler-utils           perlsgml
  spellutils                 pinentry-gnome3   gdb-doc               gvfs                     freetype2-doc          gstreamer1.0-libav            ghostscript             w3-recs
  gnu-standards              tor               gdbserver             hunspell                 libvisual-0.4-plugins  gstreamer1.0-plugins-bad      fonts-japanese-mincho   opensp
  autoconf-doc               docbook           gedit-plugins         openoffice.org-hunspell  gstreamer1.0-tools     gstreamer1.0-alsa             | fonts-ipafont-mincho  libxml2-utils
  gettext                    docbook-defguide  git-doc               | openoffice.org-core    liblcms2-utils         libx11-doc                    fonts-japanese-gothic   valgrind-dbg
  binutils-doc               docbook-dsssl     git-email             lrzip                    libtool-doc            libxcb-doc                    | fonts-ipafont-gothic  valgrind-mpi
  gprofng-gui                docbook-xsl       git-gui               alsa-utils               opus-tools             libxext-doc                   fonts-arphic-ukai       kcachegrind
  binutils-gold              debian-keyring    gitk                  libasound2-plugins       pipewire               m4-doc                        fonts-arphic-uming      alleyoop
  bison-doc                  flex-doc          gitweb                libc-devtools            pulseaudio             make-doc                      fonts-nanum             valkyrie
  cmake-doc                  g++-multilib      git-cvs               glibc-doc                libraw1394-doc         diffutils-doc                 python-jinja2-doc       mesa-utils
  cmake-format               g++-14-multilib   git-mediawiki         colord                   librsvg2-bin           perl-doc                      byobu                   accountsservice
  elpa-cmake-mode            gcc-14-doc        git-svn               cups-common              speex                  libterm-readline-gnu-perl     | screenie              evince
  cpp-doc                    gcc-multilib      parcimonie            bzr                      libstdc++-14-doc       | libterm-readline-perl-perl  | iselect               xdg-desktop-portal-gnome
  gcc-14-locales             gcc-doc           xloadimage            libdv-bin                gfortran               libtap-harness-archive-perl   ncurses-term            debhelper

Summary:
  Upgrading: 0, Installing: 474, Removing: 0, Not Upgrading: 0
  Download size: 327 MB
  Space needed: 1317 MB / 429 GB available

Continue? [Y/n] y
```
Pressing Y it will download and install the packages that are not already installed.
