In this wiki, I'll document the interface that Uproot expects from `Source` classes, such as HTTPSource and XRootDSource. This document only describes reading because only reading has been implemented (Nov 2020).

When a user opens a file with [uproot4.open](https://uproot4.readthedocs.io/en/latest/uproot4.reading.open.html), the URL scheme determines which [Source](https://uproot4.readthedocs.io/en/latest/uproot4.source.chunk.Source.html) to use:

   * non-URL or `"file://"` defaults to [MemmapSource](https://uproot4.readthedocs.io/en/latest/uproot4.source.file.MemmapSource.html), but [MultithreadedFileSource](https://uproot4.readthedocs.io/en/latest/uproot4.source.file.MultithreadedFileSource.html) is also a good option
   * `"http://"` and `"https://"` default to [HTTPSource](https://uproot4.readthedocs.io/en/latest/uproot4.source.http.HTTPSource.html)
   * `"root://"` defaults to [XRootDSource](https://uproot4.readthedocs.io/en/latest/uproot4.source.xrootd.XRootDSource.html)
   * a non-string, non-Path object with `read` and `seek` methods is handled by [ObjectSource](https://uproot4.readthedocs.io/en/latest/uproot4.source.object.ObjectSource.html).