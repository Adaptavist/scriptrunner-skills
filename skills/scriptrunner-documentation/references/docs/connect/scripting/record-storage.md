# Record Storage

- Platform: connect
- Space: SRC
- Hierarchy: Scripting
- Doc ID: doc-src-121c63bd-c28f-4633-8930-c96739837cc7-27d68ce250d461b3
- Source: https://docs.adaptavist.com/src/latest/scripting#record-storage--en

Record storage is key-value storage that allows you to store arbitrary data as key-value pairs.

Warning: Data overwrite

At this time, record storage does not support atomic operations, meaning that two parallel invocations that write to record storage using the same key will overwrite the data.

## Scopes

Scopes are a means to limit the scope/accessibility of the record without having to manually concatenate record keys with extra values to achieve the same result. A good example is an `environment` scope. If you want to store a value that would only be accessible within the environment that the script is executed for, you would have to concatenate `environmentId` into the record key, which you can grab from the `context`. ScriptRunner Connect offers many scopes out-of-the-box, so you don't have to resort to manual record key concatenation for common use cases; however, you can still do it if you would like to use scoping behaviors that are not supported out-of-the-box.

### Available scopes in ScriptRunner Connect

-   `team` - Records are accessible through the team, additionally `teamScope` option can be used to further limit the scope. By default no `teamScope` is used, so be careful not to overwrite values,
    
    Warning: It is highly recommended to use the `teamScope` option to reduce the chance of accidental overwrites.
    
    This scope can be handy if you are implementing OAuth 2.0 connectors manually in a workspace and would like to share refreshed access keys with other workspaces.
    
-   `workspace` - Records are accessible throughout the workspace, from any environment, and from any invocation.
-   `environment` (default) - Records are accessible only from the environment where the code was invoked.
-   `invocation` - Records are accessible only during the invocation. Invocation-scoped records will be automatically deleted because you can only access the invocation-scoped record during the invocation, which is short-lived (15 minutes max).

## Options

When you create a record-storage instance, you can set options globally. You can also specify options individually at the function level, which overwrites global (instance-level) options.

### Available options in ScriptRunner Connect

-   `scope` - Specifies the scope (available options are `team`, `workspace`, `environment` (default), and `invocation)`.
-   `teamScope` - Specifies an additional scope as a random string that will be used to limit accessibility. It can only be specified if the team scope is used.
-   `retryOn429` -What happens when a call is rate-limited. It is an object with 3 settings:
    -   `enabled`: Retries a rate-limited call automatically, waiting a little longer before each attempt. Default: `true`.
        
    -   `verbose`: Writes a warning to the console on every retry. Default: `true`.
        
    -   `maxRetries`: How many times a rate-limited call is retried before it fails. Default: no limit, so the call is retried until accepted. See [Rate limits](https://docs.adaptavist.com/src/latest/scripting/record-storage#record-storage-rate-limits--en) below.
        
-   `ttl` - Stands for "Time To Live" and allows you to specify how long (in seconds) the record will be accessible. Once it expires, the record reads back as `undefined`, `valueExists` returns `false`, and its key no longer appears in `getAllKeys`. This option is useful if you don't need to keep records around forever. Default: `undefined` (records are kept until you delete them). Records in the `invocation` scope always expire within 20 minutes, whatever `ttl` says
-   `denyUpdateOverwrite` - By default, any update would overwrite the previous value. To disable this behavior and allow the update operation to fail if the record already exists, set this option to `true`. Default: `false`.
-   `secure` - Use the `secure` option to store sensitive information. The secure option adds an additional layer of encryption to the default encryption AWS provided encryption at rest. Default: false.

Tip: The `secure` option introduces an additional encryption layer, so it's slower than non-secure reads and writes. Use the `secure` option only if necessary.

## Construct record storage

To get started with Record storage, create an instance of Record storage as follows:

```
import { RecordStorage } from '@sr-connect/record-storage';
 
export default async function(event: any, context: Context): Promise<void> {
    const storage = new RecordStorage({ /** global options */});
}
```

Once the instance is created, you can access methods from it:

Note: The last argument for each function is the optional options object. If options are specified at the function level, they will overwrite any options specified at the global instance level.

If you don't like the instance access pattern, you can call functions directly by importing them:

```
import {
    setRecordValue,
    getRecordValue,
    getKeysOfAllRecords,
    deleteRecordValue,
    recordValueExists
} from '@sr-connect/record-storage';
```

Note: Since you cannot set default global (instance-level) options when using functions directly, you must explicitly specify options (if needed) on each function call as the last optional argument.

## Record keys

Record keys can contain letters, numbers, underscores (`_`) and dashes (`-`), and must be shorter than 1024 bytes. Any other character, such as `:`, `/`, `.` or a space, makes the call fail. To group related keys, join their parts with an underscore or a dash: `sync-cursor_PROJ`.

Keys are not case-sensitive: `MyKey` and `mykey` are the same record, and `getAllKeys` returns keys in lower case.

## setValue

The `setValue` method inserts or updates a record. If a record already exists, the value will be overwritten unless the `denyUpdateOverwrite` option is enabled.

Note:

ScriptRunner Connect stores record values as JSON, so you don't have to convert them to JSON and back yourself. You can store any JavaScript object, string, number, boolean or array. Storing `undefined`, `null` or a function is not allowed.

A value comes back as its JSON equivalent, which is not always the type you stored: a `Date` comes back as a string, and a `Map` or `Set` comes back as an empty object. Convert these to plain values before you store them.

You can also give the `getValue` method a type, so that the value it returns has the type you expect.

## getValue

The `getValue` method retrieves a stored value. If the value does not exist, then `undefined` is returned.

In the following example, a value with a specific type is written into the Record storage and then read back by specifying the same type when reading the value back:

```
import { RecordStorage } from '@sr-connect/record-storage';

export default async function (event: any, context: Context): Promise<void> {
    const storage = new RecordStorage({ /** options */ });

    const valueToStore: TestRecord = {
        hello: 'world'
    };

    // Store the value
    await storage.setValue('MY_KEY', valueToStore);

    // Read back the value, and specify the TestRecord type
    const value = await storage.getValue<TestRecord>('MY_KEY');
}

interface TestRecord {
    hello: string;
}
```

In this case you can take advantage of TypeScript's type system:

## valueExists

The `valueExists` method checks if a given value exists and returns either `true` or `false`. Using the `getValue` method returns the entire body, so use the `valueExists` function if you just need to check if a record with a given key already exists.

For example:

```
import { RecordStorage } from '@sr-connect/record-storage';

export default async function (event: any, context: Context): Promise<void> {
    const storage = new RecordStorage({ /** options */ });

    const valueExists = await storage.valueExists('MY_KEY');

    if (valueExists) {
        // Do something if the record exists
    } else {
        // Do something if the record does not exist
    }
}
```

## deleteValue

The deleteValue method deletes the record.

Note: Deletion idempotency

The delete operation is idempotent, meaning that if you try to delete an item that does not exist, the delete operation will still succeed.

For example:

```
import { RecordStorage } from '@sr-connect/record-storage';

export default async function (event: any, context: Context): Promise<void> {
    const storage = new RecordStorage({ /** options */ });

    await storage.deleteValue('MY_KEY');
}
```

## getAllKeys

Use the `getAllKeys` method to retrieve all keys:

```
{
    keys: string[]; // List of all keys
    lastEvaluatedKey?: string; // Last evaluated key if there are more keys available that couldn't fit into the current response
}
```

Note: Pagination

Responses from this function can be paginated. If `lastEvaluatedKey` is present, it means that there may be more keys available that didn't fit into this response. To view the additional keys, repeat the operation by taking the `lastEvaluatedKey` value from the response and passing it as an option to a new request. Repeat this process until `lastEvaluatedKey` is `undefined`.

Example of implementation of pagination traversal:

```
import { RecordStorage } from '@sr-connect/record-storage';

export default async function (event: any, context: Context): Promise<void> {
    const storage = new RecordStorage({ /** options */ });

    const keys: string[] = [];
    let lastEvaluatedKey: string | undefined;

    while (true) {
        const response = await storage.getAllKeys({ lastEvaluatedKey });
        keys.push(...response.keys); // Push existing keys to keys list

        if (response.lastEvaluatedKey) {
            lastEvaluatedKey = response.lastEvaluatedKey; // If 'lastEvaluatedKey' is present then store it and repeat the operation
        } else {
            break; // If not then break the loop
        }
    }

    // Log out all the collected keys
    console.log(keys);
}
```

## Rate limits

Record storage calls are rate-limited. If you go over the allowed quota, the call is blocked and returns the status code 429. By default, the `@sr-connect/record-storage` package retries a rate-limited call automatically, waiting a little longer before each attempt, and writes a warning to the console on every retry. It keeps retrying until the call is accepted.

Use the `retryOn429` option to change this:

| Setting | What it does | Default |
| --- | --- | --- |
| `enabled` | Retries a rate-limited call automatically. Set it to `false` to fail on the first 429 instead. | `true` |
| `verbose` | Writes a warning to the console on every retry. | `true` |
| `maxRetries` | How many times a rate-limited call is retried before it fails with the 429 error. A whole number, `0` or more; `0` fails on the first 429 without retrying. | No limit |

Set `maxRetries` when your script has to finish within a set time, or should give up and handle the error rather than wait. Leave it out to keep retrying until the call is accepted.

Note: `maxRetries` needs version 1.2.0 or later of `@sr-connect/record-storage`. An older version ignores it and retries until the call is accepted. Update the package in your workspace's [package manager](https://docs.adaptavist.com/src/latest/workspaces/package-manager) before you use it.

Here is an example that keeps automatic retries on, stops after five retries, turns off the warnings, and handles the error once the retries run out:

```
import { RecordStorage } from '@sr-connect/record-storage';

export default async function (event: any, context: Context): Promise<void> {
    // Create a new Record Storage instance with its own retry options
    const storage = new RecordStorage({
        retryOn429: {
            enabled: true, // Retry rate-limited calls automatically (the default)
            maxRetries: 5, // Give up after 5 retries
            verbose: false // Don't write a warning on every retry
        }
    });

    try {
        // You can also set `retryOn429` on a single call. It is merged with the instance options, so this call
        // retries up to 10 times and keeps the other settings above
        const value = await storage.getValue('KEY', { retryOn429: { maxRetries: 10 } });
    } catch (e) {
        if (e instanceof ServiceError && e.errorCode === 429) {
            // Still rate limited after every retry
        }
    }
}
```

To turn automatic retries off and handle every 429 yourself, set `enabled` to `false`:

```
const storage = new RecordStorage({
    retryOn429: {
        enabled: false // Fail on the first 429
    }
});
```

Tip: When a script writes many records in a loop, set `verbose` to `false`. Each retry warning is a line in the [console log](https://docs.adaptavist.com/src/latest/workspaces/console-log), and a burst of retries can fill it up.
