The Environments layer provides the lowest-level API available. [Environment](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Environment.java) encapsulates one or more [stores](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Store.java) that contain data. This encapsulation allows to perform read/modify operations against multiple stores within a single [transaction](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Transaction.java).

In short, [Environment](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Environment.java) is a transactional key-value storage. [Store](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Store.java) is a named collection of key/value pairs. If a `Store` is opened to be able to contain duplicate keys then it is map, otherwise it is a multi-map. Also `Store` can be thought as a table with two columns, one for keys and another for values. Both keys and values are managed using instances of [ByteIterable](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/ByteIterable.java). You can use [cursors](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Cursor.java) to iterate over a `Store`, to find nearest key or key/value pair, etc. All operations can only be performed within a transaction. API as well as implementation live in the _jetbrains.exodus.env_ package.

[Data Environments](https://github.com/JetBrains/xodus/wiki/Environments#data-environments)
<br>[Transactions](https://github.com/JetBrains/xodus/wiki/Environments#transactions)
<br>[ByteIterables](https://github.com/JetBrains/xodus/wiki/Environments#byteiterables)
<br>[Bindings](https://github.com/JetBrains/xodus/wiki/Environments#bindings)
<br>[Stores](https://github.com/JetBrains/xodus/wiki/Environments#stores)
<br>&nbsp;&nbsp;&nbsp;&nbsp;[Writing](https://github.com/JetBrains/xodus/wiki/Environments#writing)
<br>&nbsp;&nbsp;&nbsp;&nbsp;[Reading](https://github.com/JetBrains/xodus/wiki/Environments#reading)
<br>&nbsp;&nbsp;&nbsp;&nbsp;[Deleting](https://github.com/JetBrains/xodus/wiki/Environments#deleting)
<br>&nbsp;&nbsp;&nbsp;&nbsp;[ContextualStore](https://github.com/JetBrains/xodus/wiki/Environments#contextualstore)
<br>[Cursors](https://github.com/JetBrains/xodus/wiki/Environments#cursors)
<br>&nbsp;&nbsp;&nbsp;&nbsp;[Traversing key/value Pairs](https://github.com/JetBrains/xodus/wiki/Environments#traversing-keyvalue-pairs)
<br>&nbsp;&nbsp;&nbsp;&nbsp;[Navigating to Keys and Values](https://github.com/JetBrains/xodus/wiki/Environments#navigating-to-keys-and-values)
<br>&nbsp;&nbsp;&nbsp;&nbsp;[Deleting key/value Pair](https://github.com/JetBrains/xodus/wiki/Environments#deleting-keyvalue-pair)
<br>&nbsp;&nbsp;&nbsp;&nbsp;[Range Search](https://github.com/JetBrains/xodus/wiki/Environments#range-search)

### Data Environments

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

After finishing working with the Environment you should close it:
```java
env.close();
```
Before closing Environment all transactions created against it should be finished (committed or aborted). By default, it will fail if this requirement is not met.

### Transactions

[Transaction](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Transaction.java) is required for any access to data in database. Any transaction holds a database snapshot (version of the database), thus providing [snapshot isolation](https://en.wikipedia.org/wiki/Snapshot_isolation).

All changes made in a transaction are atomic and consistent if they are successfully flushed or committed. Along with snapshot isolation and configurable durability, transaction are fully [ACID-compliant](https://en.wikipedia.org/wiki/ACID). By default, transaction durability is turned off since it significantly slows down `Transaction.flush()` and `Transaction.commit()`. To turn it on, pass `true` to `EnvironmentConfig.setLogDurableWrite()`.

Transactions can be read-only or not, exclusive or not. Read-only transactions are used to only read data. Exclusive transactions are used to have successive access to database. If you have an exclusive transaction, no other transaction (except read-only) can be started against the same [Environment](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Environment.java) unless you
finish (commit or abort) your exclusive one.

Given you have an instance of `Environment` you can start the new transaction:
```java
final Transaction txn = environment.beginTransaction();
```
Starting read-only transaction:
```java
final Transaction txn = environment.beginReadonlyTransaction();
```
Attempt to modify data in read-only transaction will fail with `ReadonlyTransactionException`.

Starting exclusive transaction:
```java
final Transaction txn = environment.beginExclusiveTransaction();
```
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
This cycle is exactly the body of `Environment.executeInTransaction()` method. Method `Environment.executeInReadonlyTransaction()` has no spinning since it can't result in database version mismatch:
```java
final Transaction txn = beginReadonlyTransaction();
try {
    executable.execute(txn);
} finally {
    txn.abort();
}
```
Methods `Environment.computeInTransaction()` and `Environment.computeInReadonlyTransaction()` allow to compute and return result in a transaction.

For executing `TransactionalExecutable` or computing `TransactionalComputable` in an exlusive transaction, use methods `Environment.executeInExclusiveTransaction()` and `Environment.computeInExclusiveTransaction()`.

### ByteIterables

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
- [ArrayByteIterable](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/ArrayByteIterable.java) is useful to create ByteIterable from a byte array or its part.
- [ByteBufferByteIterable](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/ByteBufferByteIterable.java) is (similarly to `ArrayByteIterable`) an adapter to `java.nio.ByteBuffer`.
- [FileByteIterable](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/FileByteIterable.java) can be used to iterate over a region of a file.   
- [FixedLengthByteIterable](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/FixedLengthByteIterable.java) helps to create new `ByteIterable` as a part of another (source) `ByteIterable`.
- [CompoundByteIterable](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/CompoundByteIterable.java) can be used to create a compound byte iterable composed of several sub-iterables.

### Bindings

Bindings are used to represent comparable Java objects as ByteIterable. There are several inheritors of the [ComparableBinding](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/bindings/ComparableBinding.java) class, they allow to serialize a value of any Java primitive type or `java.lang.String` to `ByteIterable`, as well as to deserialize `ByteIterable` to a value. Bindings save order of values, i.e. the greater is value the greater is its `ByteIterable` entry. All inheritors of the [ComparableBinding] class contain two static methods: one for getting `ByteIterable` entry from a value, and another for getting value from an entry. E.g., [ByteBinding](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/bindings/ByteBinding.java) contains the following methods:
```java
public static byte entryToByte(@NotNull final ByteIterable entry);

public static ArrayByteIterable byteToEntry(final byte object);
```
[StringBinding](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/bindings/StringBinding.java) serializes `java.lang.String` objects to UTF-8 zero-terminated entries.
 
[IntegerBinding](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/bindings/IntegerBinding.java) and [LongBinding](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/bindings/LongBinding.java) serialize values to entries of length 4 and 8 correspondingly. In addition, these classes have a pair of methods for serialization/deserialization of non-negative values to/from compressed entries:
```java
public static ArrayByteIterable intToCompressedEntry(final int object);

public static int compressedEntryToInt(@NotNull final ByteIterable entry);

public static ArrayByteIterable longToCompressedEntry(final long object);

public static long compressedEntryToLong(@NotNull final ByteIterable bi);
```
The less is a value the shorter is its compressed entry. In some cases, compressed entries allow to significantly decrease database size. Serialization of non-negative integers and longs to compressed entries also saves values' order.   

### Stores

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

Stores are rather stateless objects, so they can be shared in multi-threaded environments. The only exceptions are `Environment.truncateStore()`, `Environment.removeStore()`and `Environment.clear()` methods. After truncating, any store should be re-opened, after removing it just cannot be used. Clearing of environment makes it empty, all the data will be lost. You can open store for each database operation, but it will result in some performance overhead. Method `Store.close()` is deprecated, it has no effect. 

##### Writing 

You can use the following methods to write key/value pairs:<br>
- [put()](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Store.java#L45)<br>
  Puts key/value pair into the store and returns the result. For stores with key duplicates, it returns `true` if the pair didn't exist in the store. For stores without key duplicates, it returns `true` if the key didn't exist or the new value differs from the existing one.
- [putRight()](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Store.java#L47)<br>
  This method is very similar to the `put()` method. It can be used if it is a priori known that the key is definitely greater than any other key in the store. In that case, no search is been done before insertion, so `putRight()` can perform several times faster than `put()`. It can be useful for auto-generated keys.
- [add()](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Store.java#L65)<br>
  Adds key/value pair to the store if the key doesn't exist. For stores with and without key duplicates, it returns `true` if and only if the key doesn't exists. So it never overwrites value of existing key.

##### Reading

Getting value by a key can be done using `get()` method. For stores without key duplicates, it returns not-null value or null if the key doesn't exist. For stores with key duplicates, it returns the smallest not-null value associated with the key or null if no one exists. To check if a key/value pair exists in the store, invoke `exists()` method. To get total number of key/value pairs in the store, use `count()` method. For more complex reading access, use [Cursors](https://github.com/JetBrains/xodus/wiki/Environments#cursors) which have richer API and are better to use.    

##### Deleting

Use [delete()](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Store.java#L74) method to delete a key/value pair by a key. For stores without key duplicates, it deletes single key/value pair and returns `true` if a pair was deleted. For stores with key duplicates, it deletes all pairs with the given key and returns `true` if any was deleted. To implement complex deletion cases, use [Cursors](https://github.com/JetBrains/xodus/wiki/Environments#cursors).  

#####ContextualStore

ContextualStore is a `Store` created by `ContextualEnvironment`. Just like `ContextualEnvironment`, it is aware of [transaction]() started in current thread. `ContextualStore` overloads all `Store`'s methods with the ones that don't accept transaction instance.
```java
final ContextualEnvironment env = Environments.newContextualInstance("/home/me/.myAppData");
final ContextualStore store = env.openStore("MyStore", StoreConfig.WITHOUT_DUPLICATES);
final ByteIterable value = store.get(stringToEntry("myKey"));
env.close();
```
In this snippet, method `get()` doesn't accept transaction, instead it calls `ContextualEnvironment.getAndCheckCurrentTransaction()` to get a transaction instance associated with current thread.

### Cursors

[Cursors](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Cursor.java) allow to access key/value pairs in both successive and random order. Cursor can be opened for a `Store` in a transaction. Finally, any cursor should always be closed. Cursor interface is `AutoCloseable`, so it's easy to use cursors with the try-with-resources statement.

##### Traversing key/value Pairs

```java
try (Cursor cursor = store.openCursor(txn)) {
    while (cursor.getNext()) {
        cursor.getKey();   // current key
        cursor.getValue(); // current value
    }
}
```
This code sample demonstrates traversing all key/value pairs of given store in ascending order. Initially, `getNext()` method sets cursor to hold the first (leftmost) pair, subsequent calls to `getNext()` move cursor to the right. Use `getKey()` and `getValue()` methods to get data of the currently held by cursor pair. To traverse all the pairs in descending order, just replace the `getNext()` method with the `getPrev()` one:
```java
try (Cursor cursor = store.openCursor(txn)) {
    while (cursor.getPrev()) {
        // ...
    }
}
```
In these samples, all the keys are different if the store has no key duplicates. For stores with key duplicates, it is also possible to traverse all different keys:
```java
try (Cursor cursor = store.openCursor(txn)) {
    while (cursor.getNextNoDup()) {
        cursor.count(); // count() returns the number of key/value pairs with current key.
    }
}
```
Method `getNextNoDup()` moves cursor to the next key/value pair with different key. Method `count()` returns the number of key/value pairs with current key. For stores without key duplicates, it always returns 1.

##### Navigating to Keys and Values

For stores with key duplicates, you can search for a given key and traverse all key/value pairs with the same key:
```java
try (Cursor cursor = store.openCursor(txn)) {
    final ByteIterable v = cursor.getSearchKey(key);
    if (v != null) {
        // there is a value for specified key, the variable v contains the leftmost value
        while (cursor.getNextDup()) {
            // this loop traverses all pairs with the same key, values differ on each iteration
        }
    }    
}
```
For stores with key duplicates, you can search for a given key and value:
```java
try (Cursor cursor = store.openCursor(txn)) {
    if (cursor.getSearchBoth(key, value)) {
        // cursor moved to specified pair
    }    
}
```

##### Deleting key/value Pair

For stores with key duplicates, you can't delete given key/value pair using `Store` methods. Cursor allows to navigate to specified key/value pair and delete it: 
```java
try (Cursor cursor = store.openCursor(txn)) {
    if (cursor.getSearchBoth(key, value)) {
        cursor.deleteCurrent();
    }    
}
```

##### Range Search

Cursors allow to navigate to the nearest key or key/value pair which is equal to or greater than specified one. For that, use the following methods:
- [getSearchKeyRange()](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Cursor.java#L71)<br>
  Moves the cursor to the first pair in the store whose key is equal to or greater than the specified key. It returns not-null value if it succeeds or null if nothing is found.  
- [getSearchBothRange()](https://github.com/JetBrains/xodus/blob/master/openAPI/src/main/java/jetbrains/exodus/env/Cursor.java#L76)<br>
  Moves the cursor to the first pair in the store whose key matches the specified key and whose value is equal to or greater than the specified value. If the store supports key duplicates, then on matching the key, the cursor is moved to the duplicate pair with the smallest value that is equal to or greater than the specified value. Like the `getSearchKeyRange()` method, it returns not-null value if it succeeds or null if nothing is found.