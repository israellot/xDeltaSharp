# XDeltaSharp compatibility and limits

- Core encoding takes both inputs in memory. It emits VCDIFF with the default code table and uncompressed sections. A file extension alone cannot establish compatibility.
- For LZMA secondary compression, install [xdelta.Lzma](../src/XDeltaSharp.Lzma/README.md) and call LzmaVcdiff.Decode. Bound expanded sections and dictionary memory as well as output. Custom code tables and arbitrary secondary codecs are outside core support.
- For embedded BLAKE3 digests, install [xdelta.Blake3](../src/XDeltaSharp.Blake3/README.md). Verify permits missing armor. Require enforces a target digest and applicable source digests. Authenticate the expected result independently.
- Stream decoding reads the patch sequentially. Source copies need readable, seekable input. Copies from earlier target windows need readable, seekable output. The caller owns the streams.
- Default limits allow Array.MaxLength encoded bytes per stream window, 64 MiB decoded per window and unrestricted total output. Set all applicable limits for downloaded data. A failed decode can leave partial or unverified output.
- Native AOT, trimming and Unity are untested. Test on the actual runtime before relying on them.
