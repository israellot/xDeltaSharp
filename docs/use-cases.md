# Incremental file updates and game assets

## Ship an update to several installed versions

Build one patch per supported base and record its source hash, target hash, target length and download URL in an authenticated manifest. Pick by actual installed hash. Prefer a full download when the base is unknown or a patch costs more. A chain saves server storage at the cost of extra intermediate writes and failure points.

## Apply xdelta3 patches without native dependencies

For the default table and uncompressed sections, use the managed xdelta package. If you control the producer, use `xdelta3 -e -S none -s base.bin new.bin update.vcdiff`. Test both directions with a representative multi-window fixture. See [compatibility](limitations.md) for LZMA and armor.

## Update Unity asset bundles with a launcher

Unity and IL2CPP compatibility are untested. One practical architecture is a separate .NET 8+ launcher that patches closed bundles before starting the game. For in-player integration, verify the actual scripting profile, target platform and build backend can load and run the package first. Repacking a bundle can shift or scramble matching bytes. Measure patch sizes on shipped bundles and retain a full download path.
