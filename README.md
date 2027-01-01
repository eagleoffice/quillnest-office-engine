# Office engine of Quillnest

Quillnest uses LibreOffice 26.8.4.1 with the changes in `patches`. LibreOffice and these changes are under the Mozilla Public License 2.0, see `LICENSE`.

To get the source of the engine, put LibreOffice's own source together from its parts, unpack it, and apply the patches in the order of their numbers:

```
cat sources/libreoffice-26.8.4.1.tar.xz.part-* | tar -xJ
cd libreoffice-26.8.4.1
for p in $(ls -v ../patches/*.patch); do patch -p1 < $p; done
```

`ls -v` keeps the order of the numbers, so 100 comes after 99. Each patch says at its top what it changes and why.

To build it, copy `android.input` or `desktop.input` to `autogen.input`, then run `./autogen.sh` and `make build`. LibreOffice's own guide has what a computer needs for that.

For Android, `make build` makes the parts. LibreOffice's own step puts them together into `liblo-native-code.so`, which then lies in `android/jniLibs/arm64-v8a`:

```
gb_UnpackedTarball_workdir=$PWD/workdir/UnpackedTarball make cmd cmd="make -C android/source link-so"
```

Quillnest links a small start-up file of its own into it, so that the engine reads its data from a folder and not from an APK.

`sources` also holds the unchanged sources of the libraries under the Mozilla Public License that belong to the engine for Android: cairo, hunspell, hyphen, liblangtag, libetonyek, libepubgen, libmwaw, libodfgen, librevenge, libstaroffice, libvisio, libwps and NSS. LibreOffice's build puts them into `external/tarballs` and applies LibreOffice's own patches to them, which are in its source. GitHub takes no file above 100 MB, so LibreOffice and NSS are in parts: join them with `cat` in the order of their numbers. `SHA256SUMS` has the checksums of the whole files.

Quillnest is not made or endorsed by The Document Foundation. LibreOffice is a trademark of The Document Foundation.
