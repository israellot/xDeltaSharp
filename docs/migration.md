# Move from xdelta3 or upgrade XDeltaSharp to v3

## Replace a native decoder

Keep a known base, patch and expected target from the old pipeline. For patches made with `xdelta3 -e -S none -s base.bin new.bin update.vcdiff`, replace the decode subprocess with `Vcdiff.Decode(source, patch, destination, options)`. Supply streams and a VcdiffDecodeOptions instance. Compare the output byte for byte. For LZMA patches use the managed add-on or regenerate compatible patches.

To test a new managed encoder against an existing receiver, save the result of `Vcdiff.Encode(original, updated)` and run `xdelta3 -d -s base.bin update.vcdiff restored.bin`. Compare restored.bin with new.bin. Different valid encoders can produce different patch bytes.

## Upgrade the NuGet packages together

Version 3 keeps the patch format and moves settings into options objects. Replace DecodeWithLimits with Decode plus VcdiffDecodeOptions. Replace DecodeWithSecondaryLimits with LzmaVcdiff.Decode plus LzmaDecodeOptions. Move armor into the decode options. Simple two-input calls stay the same.

```csharp
using XDeltaSharp;

var original = "before"u8;
var patch = Vcdiff.Encode(original, "after"u8,
    new VcdiffEncodeOptions { CompressionLevel = 6, Optimize = true });
var result = Vcdiff.Decode(original, patch,
    new VcdiffDecodeOptions { MaxOutputBytes = 1024 });
if (!"after"u8.SequenceEqual(result)) throw new InvalidDataException();
```
