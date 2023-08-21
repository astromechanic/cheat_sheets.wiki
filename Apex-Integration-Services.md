To test REST callouts, implement HttpCalloutMock: 
```
@IsTest
global class AnimalLocatorMock implements HttpCalloutMock {
    
    // We can set different status codes in constructor
    private Integer statusCode;

    public AnimalLocatorMock(Integer statusCode) {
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
private class AnimalLocatorTest {
    @IsTest
    static void testAnimalLocatorSuccess() {
        Test.setMock(HttpCalloutMock.class, new AnimalLocatorMock(200)); 
        String nameResult = AnimalLocator.getAnimalNameById(2);
        System.assertEquals('bear', nameResult, 'Must be bear');
    }
}
```

