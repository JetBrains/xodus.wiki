[JMH](http://openjdk.java.net/projects/code-tools/jmh/) is used to build and run benchmarks. [Benchmark results](https://github.com/JetBrains/xodus/blob/master/benchmarksresults.txt) are obtained on a PC running under Windows 7 with Intel(R) Core(TM) i7-3770 3.4 GHz CPU and 64-bit JRE build 1.8.0_77-b03 with the following parameters: `-Xms1g -Xmx1g`. Nothing else is configured and tests run with default settings. To get results in your environment, run in the project root directory:

    ./gradlew benchmarks

#### Tokyo Cabinet Benchmark

[Tokyo Cabinet Benchmark](http://fallabs.com/tokyocabinet/benchmark.pdf) is useful for comparing the performance of key/value storages. For one million 8-char string keys ('00000000', '00000001', etc.) and values equal to the keys, four operations are measured:

1. writing all key/value pairs in ascending order;
2. writing all key/value pairs in random order;
3. reading all key/value pairs in ascending order;
4. reading all key/value pairs in random order.

Currently, benchmark results are available for [Xodus stores](https://github.com/JetBrains/xodus/wiki/Environments#stores) with key prefixing (Patricia tree) and without (BTree), [Berkeley DB JE](http://www.oracle.com/us/products/database/berkeley-db/je/overview/index.html) databases with and without key prefixing, [MapDb](https://github.com/jankotek/MapDB) tree map, [Chronicle Map](https://github.com/OpenHFT/Chronicle-Map) and [H2 MVStore Map](http://www.h2database.com/html/mvstore.html). All the scores are in seconds per single benchmark run for one million keys. Excerpt of the output of the build running benchmarks is as follows:

<pre><code>
# Run complete. Total time: 02:13:06

Benchmark                                                             Mode  Cnt   Score   Error   Units
chronicle.JMHChronicleMapTokyoCabinetReadBenchmark.randomRead           ss   16   0.589 - 0.013    s/op
chronicle.JMHChronicleMapTokyoCabinetReadBenchmark.successiveRead       ss   16   0.095 - 0.002    s/op
chronicle.JMHChronicleMapTokyoCabinetWriteBenchmark.randomWrite         ss   16   0.897 - 0.030    s/op
chronicle.JMHChronicleMapTokyoCabinetWriteBenchmark.successiveWrite     ss   16   0.803 - 0.060    s/op
env.JMHEnvTokyoCabinetReadBenchmark.randomRead                          ss   60   2.301 - 0.044    s/op
env.JMHEnvTokyoCabinetReadBenchmark.successiveRead                      ss   60   0.087 - 0.005    s/op
env.JMHEnvTokyoCabinetWriteBenchmark.randomWrite                        ss   60   2.208 - 0.054    s/op
env.JMHEnvTokyoCabinetWriteBenchmark.successiveWrite                    ss   60   0.691 - 0.014    s/op
env.JMHEnvWithPrefixingTokyoCabinetReadBenchmark.randomRead             ss   60   1.189 - 0.022    s/op
env.JMHEnvWithPrefixingTokyoCabinetReadBenchmark.successiveRead         ss   60   0.271 - 0.047    s/op
env.JMHEnvWithPrefixingTokyoCabinetWriteBenchmark.randomWrite           ss   60   1.667 - 0.070    s/op
env.JMHEnvWithPrefixingTokyoCabinetWriteBenchmark.successiveWrite       ss   60   0.769 - 0.067    s/op
je.JMH_JETokyoCabinetReadBenchmark.randomRead                           ss   60   3.208 - 0.027    s/op
je.JMH_JETokyoCabinetReadBenchmark.successiveRead                       ss   60   1.252 - 0.189    s/op
je.JMH_JETokyoCabinetWriteBenchmark.randomWrite                         ss   60   5.844 - 0.145    s/op
je.JMH_JETokyoCabinetWriteBenchmark.successiveWrite                     ss   60   3.441 - 0.187    s/op
je.JMH_JEWithPrefixingTokyoCabinetReadBenchmark.randomRead              ss   60   3.504 - 0.070    s/op
je.JMH_JEWithPrefixingTokyoCabinetReadBenchmark.successiveRead          ss   60   1.302 - 0.200    s/op
je.JMH_JEWithPrefixingTokyoCabinetWriteBenchmark.randomWrite            ss   60   5.905 - 0.205    s/op
je.JMH_JEWithPrefixingTokyoCabinetWriteBenchmark.successiveWrite        ss   60   3.411 - 0.209    s/op
h2.JMH_MVStoreTokyoCabinetReadBenchmark.randomRead                      ss   16  16.363 - 0.489    s/op
h2.JMH_MVStoreTokyoCabinetReadBenchmark.successiveRead                  ss   16   0.102 - 0.004    s/op
h2.JMH_MVStoreTokyoCabinetWriteBenchmark.randomWrite                    ss   16   2.239 - 0.260    s/op
h2.JMH_MVStoreTokyoCabinetWriteBenchmark.successiveWrite                ss   16   0.692 - 0.212    s/op
mapdb.JMHMapDbTokyoCabinetReadBenchmark.randomRead                      ss   16   6.705 - 0.196    s/op
mapdb.JMHMapDbTokyoCabinetReadBenchmark.successiveRead                  ss   16   0.274 - 0.091    s/op
mapdb.JMHMapDbTokyoCabinetWriteBenchmark.randomWrite                    ss   16  21.822 - 0.380    s/op
mapdb.JMHMapDbTokyoCabinetWriteBenchmark.successiveWrite                ss   16  26.588 - 0.517    s/op
</code></pre>

The same results in table form:
<table>
<tr><td></td><th>Random Read</th><th>Successive Read</th><th>Random Write</th><th>Successive Write</th></tr>
<tr><th><a href="https://github.com/JetBrains/xodus/wiki/Environments#stores">Xodus store</a> with key prefixing (Patricia)</th><td>1.189</td><td>0.271</td><td>1.667</td><td>0.769</td></tr>
<tr><th><a href="https://github.com/JetBrains/xodus/wiki/Environments#stores">Xodus store</a> without key prefixing (BTree)</th><td>2.301</td><td>0.087</td><td>2.208</td><td>0.691</td></tr>
<tr><th><a href="http://www.oracle.com/us/products/database/berkeley-db/je/overview/index.html">BDB JE</a> database with key prefixing</th><td>3.504</td><td>1.302</td><td>5.905</td><td>3.411</td></tr>
<tr><th><a href="http://www.oracle.com/us/products/database/berkeley-db/je/overview/index.html">BDB JE</a> database  without key prefixing</th><td>3.208</td><td>1.252</td><td>5.844</td><td>3.441</td></tr>
<tr><th><a href="https://github.com/jankotek/MapDB">MapDB</a> tree map</th><td>6.705</td><td>0.274</td><td>21.822</td><td>26.588</td></tr>
<tr><th><a href="https://github.com/OpenHFT/Chronicle-Map">Chronicle Map</a></th><td>0.589</td><td>0.095</td><td>0.897</td><td>0.803</td></tr>
<tr><th><a href="http://www.h2database.com/html/mvstore.html">H2 MVStore Map</a></th><td>16.363</td><td>0.102</td><td>2.239</td><td>0.692</td></tr>
</table>