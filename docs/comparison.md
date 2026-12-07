# Binary delta compression in C# compared with native xdelta3

An updater has two budgets. The server pays to find reusable byte ranges. Each client pays to download the remaining bytes and reconstruct the file. Measure those costs separately before choosing a codec or raising the compression level.

## What one file pair tells us

On two 1.25 MB editions of *Moby-Dick*, level 3 produced 21,287 bytes with XDeltaSharp and 21,534 bytes with xdelta3. Both transfers are about 1.7% of the target. On Apple M1, median encoding took 2.29 ms in managed code and 5.58 ms in native code. Decoding the same native patch took 0.21 and 0.22 ms respectively. On AMD EPYC 9V74 the native decoder finished slightly earlier, 0.15 versus 0.17 ms.

The [benchmark](../benchmarks/README.md#reproduce-the-readme-comparison) runs .NET 11 and xdelta3 3.2.2 in process with memory buffers. It excludes disk, network and process startup. The [level sweep](../benchmarks/Results/MobyDick-xdelta3-net11.csv) shows the tradeoff as the encoder searches harder.

## Repeat on release artifacts

Take consecutive shipping builds and one older supported base. For each pair, compare a full compressed download with the actual transported patch. Record creation time, peak memory, apply time and final digest on representative client hardware. Include a repacked or encrypted asset where matches may disappear.

If clients already receive xdelta3 patches, migrate one side at a time using the [interop checks](migration.md). A managed decoder can simplify deployment even when decode times are close. Keep a full-file fallback for missing bases and interrupted installs.
