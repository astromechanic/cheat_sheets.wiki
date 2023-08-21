## REST Callouts
To test REST callouts, implement HttpCalloutMock: 
```
@IsTest
global class MyTestMock implements HttpCalloutMock {
    
    // We can set different status codes in constructor
    private Integer statusCode;

    public MyTestMock(Integer statusCode) {
         this.statusCode = statusCode;
    }

    global HTTPResponse respond(HTTPRequest request) {
        HttpResponse response = new HttpResponse();
        response.setHeader('Content-Type', 'application/json');
        response.setStatusCode(statusCode);
         
        if (statusCode == 200) {
            response.setBody('{"animal":{"id":2,"name":"bear","eats":"berries, campers, adam seligman","says":"yum yum"}}');
        } else if (statusCode == 404) {
            response.setBody('{"error": "Animal not found"}');
        }
        
        return response;
    }
}
```

Test class:
```
@IsTest
private class MyClassTest {
    @IsTest
    static void testSuccess() {
        Test.setMock(HttpCalloutMock.class, new MyTestMock(200)); 
        String nameResult = MyClass.getNameById(2);
        System.assertEquals('bear', nameResult, 'Must be bear');
    }
}
```

## SOAP Callouts
To test SOAP callouts, implement WebServiceMock.
```
@IsTest
global class MyServiceMock implements WebServiceMock {
    global void doInvoke(
        Object stub,
        Object request,
        Map<String, Object> response,
        String endpoint,
        String soapAction,
        String requestName,
        String responseNS,
        String responseName,
        String responseType
    ) {
        // start - specify the response you want to send
        MyService.doResponse response_x = new MyService.doResponse();
        response_x.return_x = new String[]{'Park 1', 'Park 2', 'Park 3'};
        // end
        response.put('response_x', response_x); 
    }
}
```
Unit test:
```
@IsTest
private class MyUnitTest {
    
    @IsTest static void testCountry() {
        Test.setMock(WebServiceMock.class, new MyServiceMock());

        String countryName = 'Germany';
        String[] result = ParkLocator.country(countryName);

        System.assertEquals(result[0], 'Park 1', 'Should be park 1');
    }
}
```

## Apex Web Services
The base URL endpoint is: https://yourInstance.my.salesforce.com/services/apexrest/
If the web service is a part of a package: https://instance.my.salesforce.com/services/apexrest/packageNamespace/MyMethod/
