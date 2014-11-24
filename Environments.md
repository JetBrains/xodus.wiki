The Environments layer provides the lowest-level API available. In short, Environment is a transactional key-value storage. Data is handled through named _stores_, which actually are sorted maps. One can use cursors to iterate over a store, to find nearest key or key/value pair, etc. All operations can only be performed within a transaction. API as well as implementation live in the _jetbrains.exodus.env_ package.

#### Opening Environments

To open an Environment, you have to create an instance of Environment with the help of the Environments class.

    Environment env = Environments.newInstance("/Users/me/.myAppData");

This is the simplest way to open Environment. It is the same as:

    Environment env = Environments.newInstance(new File("/Users/me/.myAppData"));

These methods open existing database or create the new one in the directory passed as a parameter. It's impossible to share single database directory amongst different environments. An attempt to do this (from within any process, current or not) will fail.
The methods create environments with default _EnvironmentConfig_. EnvironmentConfig aggregates settings which control environment's behaviour. E.g., to open an environment with disabled garbage collector proceed like the following:

    EnvironmentConfig config = new EnvironmentConfig();
    config.setGcEnabled(false);
    return Environments.newInstance(dir, config);

In case you'd like transactions to be bound to Java threads, using Environments class you can also open a _ContextualEnvironment_:

    ContextualEnvironment env = Environments.newContextualInstance("/Users/me/.myAppData");

Contextual environments differ from ordinary environments only in that they are always aware of transaction started in current thread. There is `getCurrentTransaction()` method to get instance of current transaction if any exists. Method `getAndCheckCurrentTransaction()` returns not null instance of current transaction or throws `ExodusException` if there is no one.

#### Bindings

#### Stores

#### Cursors

#### Transactions