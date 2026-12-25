# Office engine of Quillnest

Quillnest uses LibreOffice 26.8.4.1 with the changes in `patches`. LibreOffice and these changes are under the Mozilla Public License 2.0, see `LICENSE`.

To get the source of the engine, take `libreoffice-26.8.4.1.tar.xz` from the release of this repository, unpack it, and apply the patches in the order of their numbers:

```
for p in patches/*.patch; do patch -p1 < $p; done
```

Each patch says at its top what it changes and why.

To build it, copy `android.input` or `desktop.input` to `autogen.input`, then run `./autogen.sh` and `make build`. LibreOffice's own guide has what a computer needs for that.

The release also holds the unchanged sources of the libraries under the Mozilla Public License that are part of the engine: cairo, hunspell, hyphen, liblangtag, libetonyek, libepubgen, libmwaw, libodfgen, librevenge, libstaroffice, libvisio, libwps and NSS. LibreOffice's build puts them into `external/tarballs` and applies LibreOffice's own patches to them, which are in its source. `SHA256SUMS` has the checksums of all of these files.

Quillnest is not made or endorsed by The Document Foundation. LibreOffice is a trademark of The Document Foundation.
