## Future Apex
```
public class SomeClass {
  @future
  public static void someFutureMethod(List<Id> recordIds) {
    ...
  }
}
```

Future apex is always static and always returns void.
They get only primitive data types as parameter. No objects!
Test future methods using more than 200 records to test scalability.

## Batch Apex
```
public class MyBatchClass implements Database.Batchable<sObject> {
    public (Database.QueryLocator | Iterable<sObject>) start(Database.BatchableContext bc) {
        return Database.getQueryLocator('SELECT ... FROM ...');
    }
    public void execute(Database.BatchableContext bc, List<P> records){
        // process each batch of records
    }
    public void finish(Database.BatchableContext bc){
        // execute any post-processing operations
    }
}

```
Test batch apex with no more than 200 records because test can execute only one batch.
Invoke a batch class:
```
MyBatchClass myBatchObject = new MyBatchClass();
Id batchId = Database.executeBatch(myBatchObject);
```

## Queueable Apex
```
public class SomeClass implements Queueable {
    public void execute(QueueableContext context) {
        // awesome code here
    }
}
```
