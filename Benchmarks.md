[JMH](http://openjdk.java.net/projects/code-tools/jmh/) is used to build and run benchmarks. [Benchmark results](https://github.com/JetBrains/xodus/blob/master/benchmarksresults.txt) are obtained on a PC running under Windows 7 with Intel(R) Core(TM) i7-3770 3.4 GHz CPU and 64-bit JRE build 1.7.0_67-b01 with the following parameters: `-Xms1g -Xmx1g`. Nothing else is configured, tests run with default settings. To get results in your environment, run in the project root directory:

    >gradle testBenchmarksJMH

#### Tokyo Cabinet Benchmark

[Tokyo Cabinet Benchmark](http://fallabs.com/tokyocabinet/benchmark.pdf) is useful for comparison of performance of key/value storages. For one million 8-char string keys ('00000000', '00000001', etc.) and values equal to the keys, 4 operations are measured:

1. writing all key/value pairs in ascedning order;
2. writing all key/value pairs in random order;
3. reading all key/value pairs in ascedning order;
4. reading all key/value pairs in random order.

Currently benchmark results are available for [Xodus stores](https://github.com/JetBrains/xodus/wiki/Environments#stores) with and without key prefixing, [Berkeley DB JE](http://www.oracle.com/us/products/database/berkeley-db/je/overview/index.html) databases with and without key prefixing, and [MapDb](https://github.com/jankotek/MapDB) tree map.

<pre><code>
# Run complete. Total time: 02:22:29

Benchmark                                                                     Mode   Samples        Score  Score error    Units
j.e.b.env.JMHEnvTokyoCabinetReadBenchmark.randomRead                            ss        60        2.674        0.018        s
j.e.b.env.JMHEnvTokyoCabinetReadBenchmark.successiveRead                        ss        60        0.163        0.052        s
j.e.b.env.JMHEnvTokyoCabinetWriteBenchmark.randomWrite                          ss        60        2.342        0.063        s
j.e.b.env.JMHEnvTokyoCabinetWriteBenchmark.successiveWrite                      ss        60        0.797        0.062        s
j.e.b.env.JMHEnvWithPrefixingTokyoCabinetReadBenchmark.randomRead               ss        60        1.302        0.017        s
j.e.b.env.JMHEnvWithPrefixingTokyoCabinetReadBenchmark.successiveRead           ss        60        0.311        0.044        s
j.e.b.env.JMHEnvWithPrefixingTokyoCabinetWriteBenchmark.randomWrite             ss        60        1.693        0.081        s
j.e.b.env.JMHEnvWithPrefixingTokyoCabinetWriteBenchmark.successiveWrite         ss        60        0.790        0.074        s
j.e.b.je.JMH_JETokyoCabinetReadBenchmark.randomRead                             ss        60        3.461        0.023        s
j.e.b.je.JMH_JETokyoCabinetReadBenchmark.successiveRead                         ss        60        1.616        0.205        s
j.e.b.je.JMH_JETokyoCabinetWriteBenchmark.randomWrite                           ss        60        6.713        0.166        s
j.e.b.je.JMH_JETokyoCabinetWriteBenchmark.successiveWrite                       ss        60        4.007        0.203        s
j.e.b.je.JMH_JEWithPrefixingTokyoCabinetReadBenchmark.randomRead                ss        60        3.873        0.104        s
j.e.b.je.JMH_JEWithPrefixingTokyoCabinetReadBenchmark.successiveRead            ss        60        1.156        0.107        s
j.e.b.je.JMH_JEWithPrefixingTokyoCabinetWriteBenchmark.randomWrite              ss        60        6.744        0.237        s
j.e.b.je.JMH_JEWithPrefixingTokyoCabinetWriteBenchmark.successiveWrite          ss        60        4.098        0.238        s
j.e.b.mapdb.JMHMapDbTokyoCabinetReadBenchmark.randomRead                        ss        16        6.978        0.227        s
j.e.b.mapdb.JMHMapDbTokyoCabinetReadBenchmark.successiveRead                    ss        16        0.308        0.097        s
j.e.b.mapdb.JMHMapDbTokyoCabinetWriteBenchmark.randomWrite                      ss        16       22.184        0.447        s
j.e.b.mapdb.JMHMapDbTokyoCabinetWriteBenchmark.successiveWrite                  ss        16       26.949        0.517        s
</code></pre>