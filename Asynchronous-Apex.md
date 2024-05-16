### Asynchronous Processing Basics

In a nutshell, async Apex is used to run processes in a separate thread (in the background) 'at a later time'. Also, increase Governor and Execution Limits

#### Future Methods
Run in their own thread, and do not start until resources are available. 

Typically used for:
- Callouts to external Web services
- Operations of some sort of resource-intensive calculation or processing of records
- Isolating DML operations on different sObject types to prevent the mixed DML error.

##### Future Method Syntax: 
Future methods are initatied by '''@future''' and only always return ***void*** and need to be static and cant pass objects as parameters, ***just IDs***; because the objects may change.

```apex
public class SomeClass {
  @future
  public static void someFutureMethod(List<Id> recordIds) {
    List<Account> accounts = [Select Id, Name from Account Where Id IN :recordIds];
    // process account records to do awesome stuff
  }
}
```
** It’s important to note that future methods are not guaranteed to execute in the same order as they are called **

##### Sample Callout Code (calling outside of salesforce)
To make a Web service callout to an external service or API, you create an Apex class with a future method that is marked with ```(callout=true)```
```apex
public class SMSUtils {
    // Call async from triggers, etc, where callouts are not permitted.
    @future(callout=true)
    public static void sendSMSAsync(String fromNbr, String toNbr, String m) {
        String results = sendSMS(fromNbr, toNbr, m);
        System.debug(results);
    }
    // Call from controllers, etc, for immediate processing
    public static String sendSMS(String fromNbr, String toNbr, String m) {
        // Calling 'send' will result in a callout
        String results = SmsMessage.send(fromNbr, toNbr, m);
        insert new SMS_Log__c(to__c=toNbr, from__c=fromNbr, msg__c=results);
        return results;
    }
}
```

##### Test Classes

Mock callout class used for testing. The Apex testing framework utilizes this ‘mock’ response instead of making the actual callout to the REST API endpoint.

```apex
@isTest
public class SMSCalloutMock implements HttpCalloutMock {
    public HttpResponse respond(HttpRequest req) {
        // Create a fake response
        HttpResponse res = new HttpResponse();
        res.setHeader('Content-Type', 'application/json');
        res.setBody('{"status":"success"}');
        res.setStatusCode(200);
        return res;
    }
}
```
The test class contains a single test method (```testSendSms()``` in this example), which tests both the asynchronous and synchronous methods as the former calls the latter.
```apex
@IsTest
private class Test_SMSUtils {
  @IsTest
  private static void testSendSms() {
    Test.setMock(HttpCalloutMock.class, new SMSCalloutMock());
    Test.startTest();
      SMSUtils.sendSMSAsync('111', '222', 'Greetings!');
    Test.stopTest();
    // runs callout and check results
    List<SMS_Log__c> logs = [select msg__c from SMS_Log__c];
    System.assertEquals(1, logs.size());
    System.assertEquals('success', logs[0].msg__c);
  }
}
```
##### Best Practices
- Ensure that future methods execute as fast as possible
- If using Web service callouts, try to bundle all callouts together in the same future method, rather than using a separate callout methods
- Conduct thorough testing at scale.
- Consider using Batch apex instead of future methods to process a large number of records asynchronously

##### Things to remember
- Future methods must be static methods, and can only return void type
- Parameters must be primitive data types, array of primitive data types, or collections of primitive data types; future cant take objects as parameters
- Future methods wont always execute in the same order they are called
- Future methods cant be used in Visual Force Controllers in getMethodName(), setMethodName(), nor in the constructor
- Cant call a future method from a future method
- ```getContent()``` and ```getContentasPDF()``` methods cant be used in methods with the @future methods calls

##### Challenge
Create an Apex class with a future method that accepts a List of Account IDs and updates a custom field on the Account object with the number of contacts associated to the Account. Write unit tests that achieve 100% code coverage for the class. Every hands-on challenge in this module asks you to create a test class.

**Create an Apex class:**
- Name: AccountProcessor
- Method name: countContacts
- The method must accept a List of Account IDs
- The method must use the @future annotation
- The method counts the number of Contact records associated to each Account ID passed to the method and updates the 'Number_Of_Contacts__c' field with this value

```apex
public class AccountProcessor {
    @future
    public static void countContacts (List<Id> accountIds) {
        
        List<Account> accountsToUpdate = new List<Account>();
        
        List<Account> accounts = [Select Id, Name, (Select Id from Contacts) from Account Where Id IN :accountIds];
        
        // loop through each accounts
        for(Account acc:accounts){
            List<Contact> contactList = acc.Contacts;
            acc.Number_Of_Contacts__c  = contactList.size();
            accountsToUpdate.add(acc);
        }
        update accountsToUpdate;
    }
    
}
```

**Create an Apex test class:**
- Name: AccountProcessorTest
- The unit tests must cover all lines of code included in the AccountProcessor class, resulting in 100% code coverage.
```apex
@IsTest
private class AccountProcessorTest  {
    @IsTest
    private static void testCountContacts() {
        Account newAccount = new Account(Name = 'Test Account');
        insert newAccount;
        
        Contact newContact1 = new Contact(FirstName = 'John',
                                          LastName= 'Doe',
                                          AccountId= newAccount.Id);
        insert newContact1;
        
        Contact newContact2 = new Contact(FirstName = 'John',
                                          LastName= 'Deer',
                                          AccountId= newAccount.Id);
        insert newContact2;
        
        List<Id> accountIds = new List<Id>();
        accountIds.add(newAccount.Id);
            
        Test.startTest();
        AccountProcessor.countContacts(accountIds);
        Test.stopTest();
        
    }
}
```


#### Batch Apex
Run ***large jobs*** that would exceed normal processing limits (ex. Data cleansing or archiving of records)
#### Queue-able Apex
Similar to future methods, but provide additional job chaining and allow more complex data types to be used. (ex. Performing sequential processing operations with external Web services.)
#### Scheduled Apex
Schedule apex to run at a specified time. (ex. Daily or weekly tasks)