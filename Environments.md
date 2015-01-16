The Environments layer provides the lowest-level API available. In short, Environment is a transactional key-value storage. Data is handled through named _stores_, which actually are sorted maps or multimaps. One can use cursors to iterate over a store, to find nearest key or key/value pair, etc. All operations can only be performed within a transaction. API as well as implementation live in the _jetbrains.exodus.env_ package.

#### Data Environments

To open an Environment, you have to create an instance of Environment with the help of the Environments utility class.
```java
Environment env = Environments.newInstance("/Users/me/.myAppData");
```
This is the simplest way to open Environment. It is the same as:
```java
Environment env = Environments.newInstance(new File("/Users/me/.myAppData"));
```
These methods open existing database or create the new one in the directory passed as a parameter. It's impossible to share single database directory amongst different environments. An attempt to do this (from within any process, current or not) will fail.
The methods create environments with default _EnvironmentConfig_. EnvironmentConfig aggregates settings which control environment's behaviour. E.g., to open an environment with disabled garbage collector proceed like the following:
```java
EnvironmentConfig config = new EnvironmentConfig();
config.setGcEnabled(false);
return Environments.newInstance(dir, config);
```
In case you'd like transactions to be bound to Java threads, using the Environments class you can also open a _ContextualEnvironment_:
```java
ContextualEnvironment env = Environments.newContextualInstance("/Users/me/.myAppData");
```
Contextual environments differ from ordinary environments only in that they are always aware of transaction started in current thread. There is `getCurrentTransaction()` method for getting instance of transaction created in current thread if any exists. Method `getAndCheckCurrentTransaction()` returns not null instance of current transaction or throws `ExodusException` if there is no one.

After finishing working with the Environment one should close it:
```java
env.close();
```
Before closing Environment, all transactions created against it should be finished (committed or aborted). By default, closing will fail if this requirement is not met.

#### Transactions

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
If the "MyName" store doesn't exist it will be created after the transaction is flushed or committed. If it is already known that a store exists it can be opened with the `StoreConfig.USE_EXISTING' configuration. In that case, you don't need to know whther the store has duplicate keys or is it created with key prefixing.

Stores with and without key prefixing are implemented by different types of search trees. [Patricia trie](http://en.wikipedia.org/wiki/Radix_tree) is the type of search tree for stores with key prefixing, and a kind of [B+tree](http://en.wikipedia.org/wiki/B%2B_tree) - for stores without key prefixing. They differ in performance characteristics: stores with key prefixing has better random key access, whereas stores without key prefixing are preferable for sequential access in order of keys.

Stores are rather stateless objects, so they can be used without any limitations in multi-threaded environments. Though `Store` has the `close()` method, it's deprecated, and it's unnecessary to call it. Opening store for each database operation is also ok, but this will create some performance overhead.

#### Bindings

#### Cursors