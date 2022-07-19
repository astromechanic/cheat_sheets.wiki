Inline SOQL: Insert an account using anonymous Apex: 
```

Account acct = new Account(
    Name='SFDC Computing',
    Phone='(415)555-1212',
    NumberOfEmployees=50,
    BillingCity='San Francisco');
insert acct;
```

SOQL using Query Editor:
```

select Name, Phone from Account where Name='Acme'
select fields(all) from OrderItem limit 200
select Name, Phone from Account where (Name='Acme' and NumberOfEmployees>50)
select Name from Account where Name like 'Acme%' 
```

## Collections
#### List:
- ordered
- every element has an index
- any data type
- can contain duplicates
```
List<Integer> listOfNumbers = new List<Integer>();
listOfNumbers.add(1);
listOfNumbers.add(2);
```

#### Set:
- unordered
- no duplicates
- any data

#### Map:
- key-value pairs
- keys are unique
```
Map<Integer, String> mapOfStrings = new Map<Integer, String>();
mapOfStrings.put(1, 'cat');
mapOfStrings.put(2, 'dog');
mapOfStrings.put(3, 'fish');
```

Random useful things: 
```
Datetime currentDateTime = Datetime.now();
```
```
switch on expression{
   when value1 {
      ...
   }
   when value2 {
      ...
   }
}
```

Use @InvocableMethod annotation with a label attribute to allow tools like Process Builder to execute the method.
```
@InvocableMethod(label='Change Price')
public static void changePrice(..) {
   ...
}
```
### Apex Triggers
Apex Triggers are active by default when created.

Syntax:
```
trigger TriggerName on ObjectName (trigger_events) {

}
```

Events:

- before insert

- before update

- before delete

- after insert

- after update

- after delete

- after undelete
