Useful commands

Retrieve metadata
sf project retrieve start --metadata ApexClass:MyApexClass


```
sfdx force:auth:web:login -r https://login.salesforce.com
```

Export data (returns max. 2000 records)
```
sfdx force:data:tree:export -q "SELECT Id, Name FROM Product2" -u "username@example.com"
```
Import data: 
```
sfdx force:data:tree:import -f fileName.json -u "username@example.com"
```
 
