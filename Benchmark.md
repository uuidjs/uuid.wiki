We have benchmarked node-uuid on a MacBook Pro with a Core 2 Duo 2.53 GHz processor using the benchmark scripts you can find in the `benchmark/` directory, refer to `benchmark/README.md` to find out how the benchmark was run.

Results are shown in the graph below. While performance of the native libuuid module decreased since the 0.4 branch and performance of uuid-js only slightly increased, performance of node-uuid got a massive performance boost due to the 0.5 branch.


The results which this graph is based on can be found in this gist: https://gist.github.com/1379144