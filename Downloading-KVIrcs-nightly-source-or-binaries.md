## Prebuilt binaries

| OS                          | Details                                                                  |
| :-------------------------: | :----------------------------------------------------------------------: |
| ![img-windows][img-windows] | [Windows nightlies](#windows-appveyor-artifacts-instructions)            | 
| ![img-apple][img-apple]     | [http://kvirc.asokolov.org/macos/](http://kvirc.asokolov.org/macos/)                       | 
| ![img-ubuntu][img-ubuntu]   | [KVIrc Official PPA](https://launchpad.net/~kvirc/+archive/ubuntu/kvirc) |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/jessie/ jessie main```                |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/stretch/ stretch main```              |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/buster/ buster main```                |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/sid/ sid main```                      |


#### Windows Appveyor artifacts instructions
1. Visit [Appveyor Artifacts](https://ci.appveyor.com/project/DarthGandalf/kvirc/branch/master)  
2. Select the build you're interested in. You can choose between **debug** and **release** builds, both 32-bit (x86) or 64-bit (x86_64).  
3. Click on the **_Artifacts_** tab located on the right.  
4. Click on the installer to download it.  
 File link looks like e.g. ```KVIrc-4.9.2-dev-git-7162-g5d1b8667f-x86_64.exe``` (with diff build nr/hash)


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
[img-nightly]: https://github.com/kvirc/KVIrc/wiki/images/nightly.png
[img-ubuntu]: https://github.com/kvirc/KVIrc/wiki/images/ubuntu.png
[img-windows]: https://github.com/kvirc/KVIrc/wiki/images/windows.png