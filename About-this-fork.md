When I first started studying RPKI, there were a lot of RFC's to read and understand.

Moreover, several files were involved in this framework, such as manifests, CRL's, certificates and ROAs.

As a first-starter, it was very difficult to understand all of its fields, just by reading RFC's.

So I found rpki-client a very nice C project, and find out to be very easy to customize some of its test/sample programs.

After some work, I've created this test-rpki (name subject to change) to dump any file regarding RPKI repository, including some hidden fields in their internal EE certificates, usually not shown on public tools.

The main test-rpki's purpose isn't work as a relying party tool (although it may show any discrepancies against the RFCs), but serves as a studying tool for first starters.

Currently, test-rpki can also traverse files recursively from .cer and .mft, providing a JSON report output.

To do that:
```
./test-rpki -f MONITOR --local-repository <rpki cache directory> <files>
```

Where '<rpki cache directory>' is the directory containing cache files downloaded from any relying party tool, and <files> is the list of files to process.

Enjoy!
