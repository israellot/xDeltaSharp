# Generate and apply a binary patch in C#

Install **xdelta** from NuGet. The library and namespace are **XDeltaSharp**. The core runs on .NET 8 through 11 without a native xdelta3 installation.

```sh
dotnet new console -n Patcher -f net8.0
cd Patcher
dotnet add package xdelta --version 3.0.0
```

Replace Program.cs and run `dotnet run -c Release`. It prints the patch size and fails if reconstruction changes any byte.

```csharp
using XDeltaSharp;

var original = "catalog revision one"u8;
var updated = "catalog revision two"u8;
byte[] patch = Vcdiff.Encode(original, updated);
byte[] restored = Vcdiff.Decode(original, patch);
if (!updated.SequenceEqual(restored))
    throw new InvalidDataException("Round trip failed");
Console.WriteLine(patch.Length);
```

The sender needs both versions. The recipient needs the patch and the exact original bytes. A tiny patch can exceed the size of the new file because each patch carries format headers.

## Further reading

[Use cases](use-cases.md) · [Limitations](limitations.md) · [More examples](examples.md) · [Agent skill](https://github.com/israellot/agent-skills/tree/main/skills/dotnet-binary-delta)
