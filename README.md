# DroidDeck Drivers

Downloads for DroidDeck's Turnip drivers. Each release carries:

- `DD-Turnip-vX.Y.Z.zip`: the Android driver (`android/`) and the Linux ARM64 driver (`linux/`), indexed by `manifest.json`, with `NOTICE` and `LICENSES/`
- `DD-Turnip-vX.Y.Z.zip.sha256`
- `DD-Turnip-vX.Y.Z-source.tar.xz`: the Corresponding Source, Mesa at the built commit and the patches and build scripts that produced the drivers

The drivers are Mesa (MIT) with a patch set under the GNU General Public License version 3.

DroidDeck lists these under Components → GPU drivers → Manual, or import a downloaded zip there with **Import .zip**.

## Auto picks

Auto in DroidDeck always uses the newest DD-Turnip on Adreno; every other pair is a manual choice.

`auto-drivers.json` is read only by DroidDeck builds from before that change, which take the first pair in a
matching rule's `prefer` list. It lists only `dd-turnip` so those builds don't fall back to another pair. Keep
it until no supported build reads it: a missing file sends them back to their built-in table, which has fallbacks.
