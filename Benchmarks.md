[JMH Gradle Plugin](https://github.com/melix/jmh-gradle-plugin) is used to build and run benchmarks. Benchmark results are obtained on a PC running under Windows 7 with Intel(R) Core(TM) i7-3770 3.4 GHz CPU and 64-bit JRE build 1.8.0_112-b15 with the following parameters: `-Xms1g -Xmx1g`. Nothing else is configured and tests run with default settings. To get results in your environment, run in the project root directory:

    ./gradlew clean jar jmh

#### Tokyo Cabinet Benchmark

[Tokyo Cabinet Benchmark](http://fallabs.com/tokyocabinet/benchmark.pdf) is useful for comparing the performance of key/value storages. For one million 8-char string keys ('00000000', '00000001', etc.) and values equal to the keys, four operations are measured:

1. writing all key/value pairs in ascending order;
2. writing all key/value pairs in random order;
3. reading all key/value pairs in ascending order;
4. reading all key/value pairs in random order.

Currently, benchmark results are available for [Xodus stores](https://github.com/JetBrains/xodus/wiki/Environments#stores) with key prefixing (Patricia tree) and without (BTree), [Berkeley DB JE](http://www.oracle.com/us/products/database/berkeley-db/je/overview/index.html) databases with and without key prefixing, [MapDb](https://github.com/jankotek/MapDB) tree map, [Chronicle Map](https://github.com/OpenHFT/Chronicle-Map) and [H2 MVStore Map](http://www.h2database.com/html/mvstore.html). All the scores are in seconds per single benchmark run for one million keys. Excerpt of the output of the build running benchmarks is as follows:

<pre><code>
Benchmark                                                                  Mode  Cnt   Score   Error  Units
j.e.b.chronicle.JMHChronicleMapTokyoCabinetReadBenchmark.randomRead          ss   24   0.536 - 0.014   s/op
j.e.b.chronicle.JMHChronicleMapTokyoCabinetReadBenchmark.successiveRead      ss   24   0.093 - 0.002   s/op
j.e.b.chronicle.JMHChronicleMapTokyoCabinetWriteBenchmark.randomWrite        ss   24   0.807 - 0.033   s/op
j.e.b.chronicle.JMHChronicleMapTokyoCabinetWriteBenchmark.successiveWrite    ss   24   0.705 - 0.054   s/op
j.e.b.env.JMHEnvTokyoCabinetReadBenchmark.randomRead                         ss   24   2.200 - 0.018   s/op
j.e.b.env.JMHEnvTokyoCabinetReadBenchmark.successiveRead                     ss   24   0.098 - 0.008   s/op
j.e.b.env.JMHEnvTokyoCabinetWriteBenchmark.randomWrite                       ss   24   2.009 - 0.138   s/op
j.e.b.env.JMHEnvTokyoCabinetWriteBenchmark.successiveWrite                   ss   24   0.542 - 0.025   s/op
j.e.b.env.JMHEnvWithPrefixingTokyoCabinetReadBenchmark.randomRead            ss   24   1.151 - 0.014   s/op
j.e.b.env.JMHEnvWithPrefixingTokyoCabinetReadBenchmark.successiveRead        ss   24   0.273 - 0.140   s/op
j.e.b.env.JMHEnvWithPrefixingTokyoCabinetWriteBenchmark.randomWrite          ss   24   1.573 - 0.132   s/op
j.e.b.env.JMHEnvWithPrefixingTokyoCabinetWriteBenchmark.successiveWrite      ss   24   0.670 - 0.165   s/op
j.e.b.je.JMH_JETokyoCabinetReadBenchmark.randomRead                          ss   24   3.288 - 0.026   s/op
j.e.b.je.JMH_JETokyoCabinetReadBenchmark.successiveRead                      ss   24   1.251 - 0.191   s/op
j.e.b.je.JMH_JETokyoCabinetWriteBenchmark.randomWrite                        ss   24   5.831 - 0.129   s/op
j.e.b.je.JMH_JETokyoCabinetWriteBenchmark.successiveWrite                    ss   24   3.458 - 0.180   s/op
j.e.b.je.JMH_JEWithPrefixingTokyoCabinetReadBenchmark.randomRead             ss   24   3.493 - 0.076   s/op
j.e.b.je.JMH_JEWithPrefixingTokyoCabinetReadBenchmark.successiveRead         ss   24   1.307 - 0.187   s/op
j.e.b.je.JMH_JEWithPrefixingTokyoCabinetWriteBenchmark.randomWrite           ss   24   5.937 - 0.211   s/op
j.e.b.je.JMH_JEWithPrefixingTokyoCabinetWriteBenchmark.successiveWrite       ss   24   3.416 - 0.218   s/op
j.e.b.h2.JMH_MVStoreTokyoCabinetReadBenchmark.randomRead                     ss   24  13.140 - 0.099   s/op
j.e.b.h2.JMH_MVStoreTokyoCabinetReadBenchmark.successiveRead                 ss   24   0.105 - 0.003   s/op
j.e.b.h2.JMH_MVStoreTokyoCabinetWriteBenchmark.randomWrite                   ss   24   1.831 - 0.063   s/op
j.e.b.h2.JMH_MVStoreTokyoCabinetWriteBenchmark.successiveWrite               ss   24   0.479 - 0.004   s/op
j.e.b.mapdb.JMHMapDbTokyoCabinetReadBenchmark.randomRead                     ss   24   7.162 - 0.025   s/op
j.e.b.mapdb.JMHMapDbTokyoCabinetReadBenchmark.successiveRead                 ss   24   0.121 - 0.002   s/op
j.e.b.mapdb.JMHMapDbTokyoCabinetWriteBenchmark.randomWrite                   ss   24   9.252 - 0.118   s/op
j.e.b.mapdb.JMHMapDbTokyoCabinetWriteBenchmark.successiveWrite               ss   24  11.357 - 0.114   s/op
</code></pre>

The same results in table form:
<table>
<tr><td></td><th>Random Read</th><th>Successive Read</th><th>Random Write</th><th>Successive Write</th></tr>
<tr><th><a href="https://github.com/JetBrains/xodus/wiki/Environments#stores">Xodus store</a> with key prefixing (Patricia)</th><td>1.151</td><td>0.273</td><td>1.573</td><td>0.670</td></tr>
<tr><th><a href="https://github.com/JetBrains/xodus/wiki/Environments#stores">Xodus store</a> without key prefixing (BTree)</th><td>2.200</td><td>0.098</td><td>2.009</td><td>0.542</td></tr>
<tr><th><a href="http://www.oracle.com/us/products/database/berkeley-db/je/overview/index.html">BDB JE</a> database with key prefixing</th><td>3.493</td><td>1.307</td><td>5.937</td><td>3.416</td></tr>
<tr><th><a href="http://www.oracle.com/us/products/database/berkeley-db/je/overview/index.html">BDB JE</a> database  without key prefixing</th><td>3.288</td><td>1.251</td><td>5.831</td><td>3.458</td></tr>
<tr><th><a href="https://github.com/jankotek/MapDB">MapDB</a> tree map</th><td>7.162</td><td>0.121</td><td>9.252</td><td>11.357</td></tr>
<tr><th><a href="https://github.com/OpenHFT/Chronicle-Map">Chronicle Map</a></th><td>0.536</td><td>0.093</td><td>0.807</td><td>0.705</td></tr>
<tr><th><a href="http://www.h2database.com/html/mvstore.html">H2 MVStore Map</a></th><td>13.140</td><td>0.105</td><td>1.831</td><td>0.479</td></tr>
</table>