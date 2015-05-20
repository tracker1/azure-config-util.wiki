# Azure Config Util (azure-config-util)

This module is to isolate and make available configuration settings via a centralized Azure Storage Table, as well as provide utility methods for easily accessing features of Azure Storage and SQL.

## Configuration Options

When you utilize this module, you will rely on either [passed in options, or environment variables](./ConfigurationOptions).

```js
var azureUtil = require('azure-config-util')(options);
```

## Configuration Table

Configuration values will be determined and deconstructed from a [configured table](./ConfigurationTable).


## Instance Methods

Each instance method links to more detailed information

### [config()](./GetConfigurationMethod)

Promise resolves a deconstructed configuration object from the Azure Storage Table configured.

```js
var cfg = await azureUtil.config();
var obj = cfg && cfg.someSection && cfg.someSection.someKey;
```

### [storage(name)](./GetStorageMethod)

Promise resolves to an [azure-storage-simple](https://www.npmjs.com/package/azure-storage-simple) object.

* Will use the `Section` of `storage`, where `default` is the same storage account used by the module.
* Will lookup based on a string.
* Can pass it an Azure Storage Connection String, which will resolve the connection based on said string
* Can pass it `account,key` as to arguments, which will resolve to a connection based on said combination.

```js
let storage = await azureUtil.storage(); //defaults to same account

var blobsvc = storage.createBlobService(); // base azure-storage service 
var queuesvc = storage.createQueueService(); // base azure-storage service 
var tblsvc = storage.createTableService(); // base azure-storage service 

someBlob = storage.blob('someblob'); //azure-storage-simple wrapper
someQueue = storage.queue('somequeue'); // azure-storage-simple wrapper
someTable = storage.table('someTable'); //azure-storage-simple wrapper
```


### [blob(name)](./GetBlobMethod)

Promise resolves to the `azure-storage-simple` wrapper for Azure Storage Blob (block access).

```js
let someBlob = await azureUtil.blob('someBlob'); // simple wrapper
```

### [queue(name)](./GetQueueMethod)

Promise resolves to the `azure-storage-simple` wrapper for Azure Storage Queue access.

```js
let someQueue = await azureUtil.queue('someQueue'); // simple wrapper
```

### [table(name)](./GetTableMethod/)

Promise resolves to the `azure-storage-simple` wrapper for Azure Storage Table access.

```js
let someTable = await azureUtil.table('someTable'); // simple wrapper
```

### [sql(name)](./GetSqlMethod)

Promise resolves to an [mssql-ng](https://www.npmjs.com/package/mssql-ng) connection.

```js
let bar = 12345;
let sql = await azureUtil.sql('someSqlName'); // mssql-ng

var results = sql.query`
   SELECT *
   FROM Foo
   WHERE Bar = ${bar}
`;
```
