# Choosing a binary update format in .NET

| Situation | Practical choice |
| --- | --- |
| Clients already have a known base file with many unchanged byte ranges | Measure a VCDIFF patch from XDeltaSharp (NuGet xdelta). |
| Clients lack the base, or compression or encryption changes most bytes | Compare with a compressed full download and keep that fallback. |
| A human needs to review edits | Use a line or structured diff. Binary copy instructions obscure the edits. |
| An existing updater requires another format such as BSDIFF | Use its matching codec. Formats are not interchangeable. |
| A producer already runs xdelta3 | Keep the producer and test a managed decoder against real patches. Check secondary compression first. |
| Both encoder inputs cannot fit in memory | Evaluate a file-oriented encoder such as the xdelta3 CLI. XDeltaSharp offers streaming decode. |

Compare transferred bytes **after** transport compression, peak memory, client apply time and scratch disk space. A smaller patch may still cost more than a full download on a constrained client.
