The Environments layer provides the lowest-level API available. In short, Environment is a transactional key-value storage. Data is handled through named _stores_, which actually are sorted maps or multimaps. One can use cursors to iterate over a store, to find nearest key or key/value pair, etc. All operations can only be performed within a transaction. API as well as implementation live in the _jetbrains.exodus.env_ package.

#### Data Environments

To open an Environment, you have to create an instance of Environment with the help of the [Environments](https://github.com/JetBrains/xodus/blob/master/environment/src/main/java/jetbrains/exodus/env/Environments.java) utility class.
```java
Environment env = Environments.newInstance("/home/me/.myAppData");
```
This method opens existing database or creates the new one in the directory passed as a parameter. It's impossible to share single database directory amongst different environments. An attempt to do this (from within any process, current or not) will fail.

This method creates environment with default settings. To open Environment with custom settings, use [EnvironmentConfig](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/EnvironmentConfig.java) class. E.g., to open environment with disabled garbage collector:
```java
Environment env = Environments.newInstance("/home/me/.myAppData", new EnvironmentConfig().setGcEnabled(false));
```
In case you'd like transactions to be bound to Java threads, using the Environments class you can also open a [ContextualEnvironment](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/ContextualEnvironment.java):
```java
ContextualEnvironment env = Environments.newContextualInstance("/home/me/.myAppData");
```
Contextual environment is always aware of transaction started in current thread. There is `getCurrentTransaction()` method for getting instance of transaction created in current thread if any exists. Method `getAndCheckCurrentTransaction()` returns not null instance of current transaction or throws `ExodusException` if there is no one.

After finishing working with the Environment one should close it:
```java
env.close();
```
Before closing Environment all transactions created against it should be finished (committed or aborted). By default, it will fail if this requirement is not met.

#### Transactions

To access data in the database, you need a [Transaction](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Transaction.java). Given you have an instance of Environment you can start the new transaction:
```java
final Transaction txn = environment.beginTransaction();
```
Starting read-only transaction:
```java
final Transaction txn = environment.beginReadonlyTransaction();
```
Attempt to modify data in read-only transaction will fail with `ReadonlyTransactionException`.

Any transaction should be finished, i.e. aborted or committed. Transaction can also be flushed or reverted. Methods `commit()` and `flush()` return `true` if they succeed. If any of them returns `false` the database version mismatch has happened. In that case, there are two possibilities: to abort the transaction and finish and to revert it and continue. Reverting transaction will move it to the latest (newest) database snapshot, and database operations can be repeated against it. Thus, we get a kind of optimistic spinning:
```java
final Transaction txn = beginTransaction();
try {
    while (true) {
        // do something 
        if (txn.flush()) {
            break;
        }
        txn.revert();
    }
} finally {
    txn.abort();
}
```
This cycle is exactly the body of `environment.executeInTransaction()` method. Method `environment.executeInReadonlyTransaction()` has no spinning since it can't result in database version mismatch:
```java
final Transaction txn = beginReadonlyTransaction();
try {
    executable.execute(txn);
} finally {
    txn.abort();
}
```
Methods `environment.computeInTransaction()` and `environment.computeInReadonlyTransaction()` allow to compute and return result in a transaction.

#### ByteIterables

Any key and value should be a [ByteIterable](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/ByteIterable.java). ByteIterable is a mix of iterable and array. It allows to lazily enumerate bytes without boxing. On the other hand, you can get its length using method `getLength()`. Generally, iterating over bytes of `ByteIterable` is performed by means of getting [ByteIterator](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/ByteIterator.java). `ByteIterable` is Comparable, order of ByteIterables is defined like like [this](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/util/ByteIterableUtil.java#L26):
```java
public static int compare(@NotNull final ByteIterable key1, @NotNull final ByteIterable key2) {
    return compare(key1.getBytesUnsafe(), key1.getLength(), key2.getBytesUnsafe(), key2.getLength());
}

public static int compare(@NotNull final byte[] key1, final int len1, @NotNull final byte[] key2, final int len2) {
    final int min = Math.min(len1, len2);
    
    for (int i = 0; i < min; i++) {
        final byte b1 = key1[i];
        final byte b2 = key2[i];
        if (b1 != b2) {
            return (b1 & 0xff) - (b2 & 0xff);
        }
    }

    return (len1 - len2);
}
```  
There are several built-in byte iterables:<br>
- [ArrayByteIterable](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/ArrayByteIterable.java) is useful to create ByteIterable from byte array or a part of byte array.
- [ByteBufferByteIterable](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/ByteBufferByteIterable.java) is (similarly to `ArrayByteIterable`) an adapter to `java.nio.ByteBuffer`.
- [FileByteIterable](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/FileByteIterable.java) can be used to iterate over a region of a file.   
- [FixedLengthByteIterable](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/FixedLengthByteIterable.java) helps to create new `ByteIterable` as a part of another (source) `ByteIterable`.
- [CompoundByteIterable](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/CompoundByteIterable.java) can be used to create a compound byte iterable (made of several sub-iterables).

#### Bindings

#### Stores

To open a store, you need an instance of Environment and a transaction open. Stores can be opened with and without duplicate keys, with and without key prefixing. This is controlled by the `StoreConfig` enum. For store name `"MyStore"` and `txn` as an instance of Transaction:
```java
// opening a store without key duplicates and without prefixing
Store store = env.openStore("MyStore", StoreConfig.WITHOUT_DUPLICATES, txn);
// opening a store with key duplicates and without prefixing
store = env.openStore("MyStore", StoreConfig.WITH_DUPLICATES, txn);
// opening a store without key duplicates and with prefixing
store = env.openStore("MyStore", StoreConfig.WITHOUT_DUPLICATES_WITH_PREFIXING, txn);
// opening a store with key duplicates and with prefixing
store = env.openStore("MyStore", StoreConfig.WITH_DUPLICATES_WITH_PREFIXING, txn);
```
If the "MyName" store doesn't exist it will be created after the transaction is flushed or committed. If it is known that a store definitely exists it can be opened with the `StoreConfig.USE_EXISTING` configuration. In that case, you don't need to know whether the store can have duplicate keys or was it created with key prefixing.

Stores with and without key prefixing are implemented by different types of search trees. [Patricia trie](http://en.wikipedia.org/wiki/Radix_tree) is the type of search tree for stores with key prefixing, and a kind of [B+tree](http://en.wikipedia.org/wiki/B%2B_tree) - for stores without key prefixing. They differ in performance characteristics: stores with key prefixing has better random key access, whereas stores without key prefixing are preferable for sequential access in order of keys.

Stores are rather stateless objects, so they can be used without any limitations in multi-threaded environments. The only exceptions are `Environment.truncateStore()` and `Environment.removeStore()` methods. After truncating, any store should be re-opened, after removing it just cannot be used. Opening store for each database operation is also ok, but it will result in some performance overhead. Method `close()` is deprecated, it has no effect. 

##### Writing 

You can use the following methods to write key/value pairs:<br>
- [put()](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Store.java#L45)<br>
  Puts key/value pair into the store and returns the result. For stores with key duplicates, it returns `true` if the pair didn't exist in the store. For stores without key duplicates, it returns `true` if the key didn't exist or the new value differs from the existing one.
- [putRight()](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Store.java#L47)<br>
  This method is very similar to the `put()` method. It can be used if it is a priori known that the key is definitely greater than any other key in the store. In that case, so search is been done before insertion, so `putRight()` can perform several times faster that `put()`. It can be useful for auto-generated keys.
- [add()](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Store.java#L65)<br>
  Adds key/value pair to the store if the key doesn't exist. For stores with and without key duplicates, it returns `true` if and only if the key doesn't exists. So it never overwrites value of existing key.

##### Reading

Getting value by a key can be done using `get()` method. For stores without key duplicates, it returns not-null value or null if the key doesn't exist. For stores with key duplicates, it returns the smallest not-null value associated with the key or null if no one exists. To check if a key/value pair exists in the store, invoke `exists()` method. To get total number of key/value pairs in the store, use `count()` method. For more complex reading access, use [Cursors](https://github.com/JetBrains/xodus/wiki/Environments#cursors) which have richer API and are better to use.    

##### Deleting

Use [delete()](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Store.java#L74) method to delete a key/value pair by a key. For stores without key duplicates, it deletes single key/value pair and returns `true` if a pair was deleted. For stores with key duplicates, it deletes all pairs with the given key and returns `true` if any was deleted. To implement complex deletion cases, use [Cursors](https://github.com/JetBrains/xodus/wiki/Environments#cursors).  

#### Cursors
