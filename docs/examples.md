# Apply a downloaded patch with bounded output

Use the [Patcher project](quickstart.md). This Program.cs takes the base file, patch path, a fresh staging path and the expected SHA-256 hex digest from a trusted release manifest. Check the base against that manifest before calling it. Adjust the example limits to match your producer.

```csharp
using System.Security.Cryptography;
using XDeltaSharp;

using var source = File.OpenRead(args[0]);
using var patch = File.OpenRead(args[1]);
using var staged = new FileStream(args[2], FileMode.CreateNew, FileAccess.ReadWrite);
const int MiB = 1024 * 1024;
Vcdiff.Decode(source, patch, staged, new VcdiffDecodeOptions
{
    MaxEncodedWindowBytes = 16 * MiB,
    MaxWindowBytes = 16 * MiB,
    MaxOutputBytes = 512L * MiB
});
staged.Position = 0;
if (!SHA256.HashData(staged).AsSpan().SequenceEqual(Convert.FromHexString(args[3])))
    throw new InvalidDataException("Unexpected target digest");
```

On success, close the streams before promoting the staged file. On failure discard only the staging file created by this attempt. Keep the installed copy available for recovery.

## Reuse memory for small updates

For a known target length, pass a destination span. Only the returned prefix contains the decoded bytes.

```csharp
using XDeltaSharp;

var source = "old"u8;
var patch = Vcdiff.Encode(source, "new"u8);
Span<byte> buffer = stackalloc byte[32];
int written = Vcdiff.Decode(source, patch, buffer);
if (!buffer[..written].SequenceEqual("new"u8)) throw new InvalidDataException();
```
