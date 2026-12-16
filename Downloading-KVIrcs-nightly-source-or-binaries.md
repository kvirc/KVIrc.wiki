# Stable releases
## Prebuilt binaries

| OS                          | Details                                                                  |
| :-------------------------: | :----------------------------------------------------------------------: |
| ![img-windows][img-windows] | https://github.com/kvirc/KVIrc/releases/latest                           | 
| ![img-apple][img-apple]     | https://github.com/kvirc/KVIrc/releases/latest <br> Homebrew tap: https://github.com/kvirc/homebrew-kvirc                          | 
| ![img-ubuntu][img-ubuntu]   | ```apt install kvirc```                                                  |
| ![img-debian][img-debian]   | ```apt install kvirc```                                                  |
| ![img-linux][img-linux]     | Look for KVIrc in your preferred distro package manager                  |
| ![img-freebsd][img-freebsd] | ```pkg install kvirc```                                                  |

# Nightly builds
## Prebuilt binaries

| OS                          | Details                                                                  |
| :-------------------------: | :----------------------------------------------------------------------: |
| ![img-windows][img-windows] | https://nightly.kvirc.net/                                               | 
| ![img-apple][img-apple]     | https://nightly.kvirc.net/                                               | 
| ![img-ubuntu][img-ubuntu]   | [KVIrc Official PPA](https://launchpad.net/~kvirc/+archive/ubuntu/kvirc) |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/jessie/ jessie main```                |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/stretch/ stretch main```              |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/buster/ buster main```                |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/sid/ sid main```                      |


#### Ubuntu instructions
* Add the ppa to your system update and install.
```bash
$ sudo add-apt-repository ppa:kvirc/kvirc
$ apt-get update
$ sudo apt-get install kvirc
```
>**Note:** ppa provides nightly builds for 14.04 LTS, 15.10 and 16.04 LTS for Ubuntu and variants.  
  Earlier or newer versions require manual compilation for nightly source at this time.


#### Debian instructions
* Edit your ```/etc/apt/sources.list```
```bash
$ sudo nano /etc/apt/sources.list
```
* Add the link above for your current release e.g.  
```bash
deb http://notesalexp.org/kvirc/codename/ codename main
```
* Save and close sources.list and run the following commands:
```bash
$ wget -O - http://notesalexp.org/kvirc/alexp_key.asc | apt-key add -
$ apt-get update
$ sudo apt-get install kvirc
```

## Source downloads
Via Git
```bash
$ git clone https://github.com/kvirc/KVIrc.git
```
Via tarball
```bash
$ wget https://github.com/kvirc/KVIrc/archive/master.tar.gz
```

##### **Compiling: notes and information**

If your preferred OS is not listed above, refer to the [generic building instructions](https://github.com/kvirc/KVIrc/wiki/installation) article. We also have an article on [how to compile for macOS](https://github.com/kvirc/KVIrc/wiki/Compiling-KVIrc-on-macOS).

Alternatively if you are familiar with source code packaging and providing / maintaining repositories for your preferred distro(s), you could instead help us extend the availability list above.

<!-- These are all invisible to the reader but essential to making all the markdown above work  -->
<!-- Below here are shortcuts to images -->
<!-- Usage: ![alt text][shortcut-name] -->

[img-apple]: https://github.com/kvirc/KVIrc/wiki/images/apple.png
[img-debian]: https://github.com/kvirc/KVIrc/wiki/images/debian.png
[img-freebsd]: https://github.com/kvirc/KVIrc/wiki/images/freebsd.png
[img-linux]: https://github.com/kvirc/KVIrc/wiki/images/linux.png
[img-nightly]: https://github.com/kvirc/KVIrc/wiki/images/nightly.png
[img-ubuntu]: https://github.com/kvirc/KVIrc/wiki/images/ubuntu.png
[img-windows]: https://github.com/kvirc/KVIrc/wiki/images/windows.png