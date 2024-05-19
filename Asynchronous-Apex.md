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
Run ***large jobs*** that would exceed normal processing limits (ex. Data cleansing or archiving of records).
If you have a lot of records to process, for example, data cleansing or archiving, Batch Apex is probably your best solution.

**This functionality has two awesome advantages:**
- Every transaction starts with a new set of governor limits, making it easier to ensure that your code stays within the governor execution limits.
- If one batch fails to process successfully, all other successful batch transactions aren’t rolled back

##### Batch Apex Syntax
Always start with these three main methods
`start`
- Used to collect the records or objects to be passed to the interface method executed for processing. - - Returns either a **Database.QueryLocator** object or an **Iterable** that contains the records or objects passed to the job.

_can do proper research of the differnce of QueryLocator and Iterable_

`execute`
- Performs the actual processing for each chunk or “batch” of data passed to the method. The default batch size is 200 records.
Takes the following:
- A reference to the `Database.BatchableContext` object.
- A list of sObjects, such as `List<sObject>`, or a list of parameterized types. If you are using a `Database.QueryLocator`, use the returned list.
`finish`
Used to execute post-processing operations (for example, sending an email) and is called once after all batches are processed.

```apex
public class MyBatchClass implements Database.Batchable<sObject> {
    public (Database.QueryLocator | Iterable<sObject>) start(Database.BatchableContext bc) {
        // collect the batches of records or objects to be passed to execute
    }
    public void execute(Database.BatchableContext bc, List<P> records){
        // process each batch of records
    }
    public void finish(Database.BatchableContext bc){
        // execute any post-processing operations
    }
}
```

##### Invoking a Batch Class
simply instantiate it and then call Database.executeBatch with the instance
```apex
MyBatchClass myBatchObject = new MyBatchClass();
Id batchId = Database.executeBatch(myBatchObject);
```
You can also _optionally_ pass a second scope parameter to specify the number of records that should be passed into the execute method for each batch. Pro tip: you might want to limit this batch size if you are running into governor limits.
```apex
Id batchId = Database.executeBatch(myBatchObject, 100);
```
Apex invocation creates an AsyncApexJob record so that you can track the job’s progress
```apex
AsyncApexJob job = [SELECT Id, Status, JobItemsProcessed, TotalJobItems, NumberOfErrors FROM AsyncApexJob WHERE ID = :batchId ];
```

##### Using State in Batch Apex
Batch Apex is typically **stateless**. Each execution of a batch Apex job is considered a discrete transaction. If you specify Database.Stateful in the class definition, you can maintain state across all transactions. When using Database.Stateful, only instance member variables retain their values between transactions. Maintaining state is useful for counting or summarizing records as they’re processed.

##### Sample Batch Apex Code

The following sample class finds all account records that are passed in by the start() method using a QueryLocator and updates the associated contacts with their account’s mailing address. Finally, it sends off an email with the results of the bulk job and, since we are using `Database.Stateful` to track state, the number of records updated.

```apex
public class UpdateContactAddresses implements
    Database.Batchable<sObject>, Database.Stateful {
    // instance member to retain state across transactions
    public Integer recordsProcessed = 0;
    public Database.QueryLocator start(Database.BatchableContext bc) {
        return Database.getQueryLocator(
            'SELECT ID, BillingStreet, BillingCity, BillingState, ' +
            'BillingPostalCode, (SELECT ID, MailingStreet, MailingCity, ' +
            'MailingState, MailingPostalCode FROM Contacts) FROM Account ' +
            'Where BillingCountry = \'USA\''
        );
    }
    public void execute(Database.BatchableContext bc, List<Account> scope){
        // process each batch of records
        List<Contact> contacts = new List<Contact>();
        for (Account account : scope) {
            for (Contact contact : account.contacts) {
                contact.MailingStreet = account.BillingStreet;
                contact.MailingCity = account.BillingCity;
                contact.MailingState = account.BillingState;
                contact.MailingPostalCode = account.BillingPostalCode;
                // add contact to list to be updated
                contacts.add(contact);
                // increment the instance member counter
                recordsProcessed = recordsProcessed + 1;
            }
        }
        update contacts;
    }
    public void finish(Database.BatchableContext bc){
        System.debug(recordsProcessed + ' records processed. Shazam!');
        AsyncApexJob job = [SELECT Id, Status, NumberOfErrors,
            JobItemsProcessed,
            TotalJobItems, CreatedBy.Email
            FROM AsyncApexJob
            WHERE Id = :bc.getJobId()];
        // call some utility to send email
        EmailUtils.sendMessage(job, recordsProcessed);
    }
}
```
**The code should be fairly straightforward but can be a little abstract in reality. Here’s what’s going on in more detail:**
- The start() method provides the collection of all records that the execute() method will process in individual batches. It returns the list of records to be processed by calling Database.getQueryLocator with a SOQL query. In this case we are simply querying for all Account records with a Billing Country of ‘USA’.
- Each batch of 200 records is passed in the second parameter of the execute() method. The execute() method sets each contact’s mailing address to the accounts’ billing address and increments recordsProcessed to track the number of records processed.
- When the job is complete, the finish method performs a query on the AsyncApexJob object (a table that lists information about batch jobs) to get the status of the job, the submitter’s email address, and some other information. It then sends a notification email to the job submitter that includes the job info and number of contacts updated.

##### Testing Batch Apex
In a nutshell, we insert some records, call the Batch Apex class and then assert that the records were updated properly with the correct address.
```apex
@isTest
private class UpdateContactAddressesTest {
    @testSetup
    static void setup() {
        List<Account> accounts = new List<Account>();
        List<Contact> contacts = new List<Contact>();
        // insert 10 accounts
        for (Integer i=0;i<10;i++) {
            accounts.add(new Account(name='Account '+i,
                billingcity='New York', billingcountry='USA'));
        }
        insert accounts;
        // find the account just inserted. add contact for each
        for (Account account : [select id from account]) {
            contacts.add(new Contact(firstname='first',
                lastname='last', accountId=account.id));
        }
        insert contacts;
    }
    @isTest static void test() {
        Test.startTest();
        UpdateContactAddresses uca = new UpdateContactAddresses();
        Id batchId = Database.executeBatch(uca);
        Test.stopTest();
        // after the testing stops, assert records were updated properly
        System.assertEquals(10, [select count() from contact where MailingCity = 'New York']);
    }
}
```
- In the test() method, the UpdateContactAddresses batch class is instantiated, invoked by calling Database.executeBatch and passing it the instance of the batch class.

- The call to Database.executeBatch is included within the Test.startTest and Test.stopTest block. This is where all of the magic happens. The job executes after the call to Test.stopTest. Any asynchronous code included within Test.startTest and Test.stopTest is executed synchronously after Test.stopTest.

- Finally, the test verifies that all contact records were updated correctly by checking that the number of contact records with the mailing city of ‘New York’ matches the number of records inserted (i.e., 10).

##### Best Practices
- Only use Batch Apex if you have more than one batch of records. If you don't have enough records to run more than one batch, you are probably better off using Queueable Apex.
- Tune any SOQL query to gather the records to execute as quickly as possible.
- Minimize the number of asynchronous requests created to minimize the chance of delays.
- Use extreme care if you are planning to invoke a batch job from a trigger. You must be able to guarantee that the trigger won’t add more batch jobs than the limit.

##### Challenge: Create an Apex class that uses Batch Apex to update Lead records.
Create an Apex class that implements the Database.Batchable interface to update all Lead records in the org with a specific LeadSource.
**Create an Apex class:**
- Name: `LeadProcessor`
- Interface: `Database.Batchable`
- Use a QueryLocator in the start method to collect all Lead records in the org
- The execute method must update all Lead records in the org with the LeadSource value of `Dreamforce`
```apex
public class LeadProcessor implements
Database.Batchable<sObject>{
    public Database.QueryLocator start(Database.BatchableContext bc) {
        return Database.getQueryLocator(
            'SELECT ID from Lead'
        );
    }
    public void execute(Database.BatchableContext bc, List<Lead> scope){
        List<Lead> leads = new List<Lead>();
        for (Lead lead : scope) {
            lead.LeadSource = 'Dreamforce';
            leads.add(lead);
        }
        update leads;
    }
    public void finish(Database.BatchableContext bc){
        
    }
}
```

**executing the code**
_in anonymous window_
LeadProcessor myLeads = new LeadProcessor();
Id batchId = Database.executeBatch(myLeads);

// can check in jobs, in the setup quickfind on the leftt


**Create an Apex test class:**
- Name: `LeadProcessorTest`
- In the test class, insert 200 Lead records, execute the LeadProcessor Batch class and test that all 
Lead records were updated correctly
- The unit tests must cover all lines of code included in the LeadProcessor class, resulting in 100% code coverage

```apex
@isTest
private class LeadProcessorTest {
    @testSetup
    static void setup() {
        List<Lead> leads = new List<Lead>();
        for (Integer i=0;i<200;i++) {
            leads.add(new Lead(Lastname='Lead'+i, Company='TestCode'));
        }
        insert leads;
        
    }
    @isTest static void test() {
        Test.startTest();
        LeadProcessor myLeads = new LeadProcessor();
        Id batchId = Database.executeBatch(myLeads);
        Test.stopTest();
        // after the testing stops, assert records were updated properly
        System.assertEquals(200, [select count() from Lead where LeadSource = 'Dreamforce']);
        
    }
}
```

#### Queue-able Apex
Similar to future methods, but provide additional job chaining and allow more complex data types to be used. (ex. Performing sequential processing operations with external Web services.)
Took the simplicity of future methods and the power of Batch Apex and mixed them together to form Queueable Apex!

It is called by a simple `System.enqueueJob()` method, which returns a job ID that you can monitor.

**Benefits**
- Non-primitive types: Queueable class can contain member variables of non-primitive data types, such as sObjects or custom Apex types.
- Monitoring: the method returns the ID of the AsyncApexJob record. You can use this ID to identify your job and monitor its progress, either through the Salesforce user interface in the Apex Jobs page, or programmatically by querying your record from AsyncApexJob.
- Chaining jobs: Chaining jobs is useful if you need to do some sequential processing

 You can simply create a similar future method that wraps your synchronous method like so:
```apex
@future
static void myFutureMethod(List<String> params) {
    // call synchronous method
    mySyncMethod(params);
}
```


##### Queueable Syntax
To use Queueable Apex, simply implement the `Queueable` interface.

```apex
public class SomeClass implements Queueable {
    public void execute(QueueableContext context) {
        // awesome code here
    }
}
```

Because `@future` methods are limited to primitive data types (or arrays or collections of primitives), queueable Apex is an ideal choice. The following code takes a collection of Account records, sets the parentId for each record, and then updates the records in the database.
```apex
public class UpdateParentAccount implements Queueable {
    private List<Account> accounts;
    private ID parent;
    public UpdateParentAccount(List<Account> records, ID id) {
        this.accounts = records;
        this.parent = id;
    }
    public void execute(QueueableContext context) {
        for (Account account : accounts) {
          account.parentId = parent;
          // perform other processing or callout
        }
        update accounts;
    }
}
```

To add this class as a job on the queue, execute the following code:

```apex
// find all accounts in ‘NY’
List<Account> accounts = [select id from account where billingstate = ‘NY’];
// find a specific parent account for all records
Id parentId = [select id from account where name = 'ACME Corp'][0].Id;
// instantiate a new instance of the Queueable class
UpdateParentAccount updateJob = new UpdateParentAccount(accounts, parentId);
// enqueue the job for processing
ID jobID = System.enqueueJob(updateJob);
```

You can use the new job ID to monitor progress, either through the Apex Jobs page or programmatically by querying AsyncApexJob:
```apex
SELECT Id, Status, NumberOfErrors FROM AsyncApexJob WHERE Id = :jobID
```

##### Testing Queueable Apex
The following code sample shows how to test the execution of a queueable job in a test method. It looks very similar to Batch Apex testing. To ensure that the queueable process runs within the test method, the job is submitted to the queue between the Test.startTest and Test.stopTest block. The system executes all asynchronous processes started in a test method synchronously after the Test.stopTest statement. Next, the test method verifies the results of the queueable job by querying the account records that the job updated.
```apex
@isTest
public class UpdateParentAccountTest {
    @testSetup
    static void setup() {
        List<Account> accounts = new List<Account>();
        // add a parent account
        accounts.add(new Account(name='Parent'));
        // add 100 child accounts
        for (Integer i = 0; i < 100; i++) {
            accounts.add(new Account(
                name='Test Account'+i
            ));
        }
        insert accounts;
    }
    static testmethod void testQueueable() {
        // query for test data to pass to queueable class
        Id parentId = [select id from account where name = 'Parent'][0].Id;
        List<Account> accounts = [select id, name from account where name like 'Test Account%'];
        // Create our Queueable instance
        UpdateParentAccount updater = new UpdateParentAccount(accounts, parentId);
        // startTest/stopTest block to force async processes to run
        Test.startTest();
        System.enqueueJob(updater);
        Test.stopTest();
        // Validate the job ran. Check if record have correct parentId now
        System.assertEquals(100, [select count() from account where parentId = :parentId]);
    }
}
```

##### Chaining Jobs
If you ever need to run jobs sequentially, Queueable Apex could make your life much easier. To chain a job to another job, submit the second job from the execute() method of your queueable class. You can add only one job from an executing job, which means that only one child job can exist for each parent job. For example, if you have a second class called SecondJob that implements the Queueable interface, you can add this class to the queue in the execute() method as follows:

```apex
public class FirstJob implements Queueable {
    public void execute(QueueableContext context) {
        // Awesome processing logic here
        // Chain this job to next job by submitting the next job
        System.enqueueJob(new SecondJob());
    }
}
```

##### Things to Remember
- The execution of a queued job counts once against the [shared limit for asynchronous Apex method executions](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm#asyncExecutionLimit).
- You can add up to 50 jobs to the queue with System.enqueueJob in a single transaction.
- When chaining jobs, you can add only one job from an executing job with System.enqueueJob, which means that only one child job can exist for each parent queueable job. Starting multiple child jobs from the same queueable job is a no-no.
- No limit is enforced on the depth of chained jobs, which means that you can chain one job to another job and repeat this process with each new child job to link it to a new child job. However, for Developer Edition and Trial orgs, the maximum stack depth for chained jobs is 5, which means that you can chain jobs four times and the maximum number of jobs in the chain is 5, including the initial parent queueable job.

##### Challenge: Create a Queueable Apex class that inserts Contacts for Accounts.

**Create a Queueable Apex class that inserts the same Contact for each Account for a specific state.**
Create an Apex class:
- Name: AddPrimaryContact
- Interface: Queueable
- Create a constructor for the class that accepts as its first argument a Contact sObject and a second argument as a string for the State abbreviation
- The execute method must query for a maximum of 200 Accounts with the BillingState specified by the State abbreviation passed into the constructor and insert the Contact sObject record associated to each Account. Look at the sObject clone() method.

```apex
public class AddPrimaryContact  implements Queueable {
    
    
    private Contact con;
    private String state;
    
    public AddPrimaryContact (Contact con, String state) {
        this.con = con;
        this.state = state;
    }
    
    public void execute(QueueableContext context) {
        List<Account> accounts = [SELECT Id, Name, (SELECT FirstName, LastName, Id from contacts)
                                 from Account where BillingState =: state LIMIT 200];
        List<Contact> primaryContacts = new List<Contact>();
        for (Account acc:accounts){
            Contact c = con.clone();
            c.AccountId = acc.Id;
            primaryContacts.add(c);
        }
        if (primaryContacts.size() > 0) {
            insert primaryContacts;
        }
    }
} 
```

To Execute Code:
```apex
Contact primaryContact = [SELECT Id from Contact where Id='003bm0000014FKcAAM'];
AddPrimaryContact primaryJob = new AddPrimaryContact(primaryContact, 'OR');
System.enqueueJob(primaryJob);
```

**Create an Apex test class:**
- Name: AddPrimaryContactTest
- In the test class, insert 50 Account records for BillingState NY and 50 Account records for BillingState CA
- Create an instance of the AddPrimaryContact class, enqueue the job, and assert that a Contact record was inserted for each of the 50 Accounts with the BillingState of CA
- The unit tests must cover all lines of code included in the AddPrimaryContact class, resulting in 100% code coverage

```apex
@isTest
public class AddPrimaryContactTest  {

    static testmethod void testQueueable() {
        List<Account> testAccounts = new List<Account>();
        
        for (Integer i=0;i<50;i++){
            testAccounts.add(new Account(Name='Account '+i,
                                         BillingState='CA'));
        }
        for (Integer j=0;j<50;j++){
            testAccounts.add(new Account(Name='Account '+j,
                                         BillingState='NY'));
        }
        insert testAccounts;
        
        Contact testContact = new Contact(FirstName='John', LastName='Doe');
        insert testContact;

        AddPrimaryContact addit = new AddPrimaryContact(testContact, 'CA');
        Test.startTest();
        System.enqueueJob(addit);
        Test.stopTest();
        System.assertEquals(50, [select count() from Contact where accountId in (Select Id from Account where BillingState='CA')]);
    }
}
```

#### Scheduled Apex
Schedule apex to run at a specified time. (ex. Daily or weekly tasks)

The Apex Scheduler lets you delay execution so that you can run Apex classes at a specified time. This is ideal for daily or weekly maintenance tasks using Batch Apex. 

##### Scheduled Apex Syntax
To invoke Apex classes to run at specific times, first implement the Schedulable interface for the class. Then, schedule an instance of the class to run at a specific time using the System.schedule() method.

```apex
public class SomeClass implements Schedulable {
    public void execute(SchedulableContext ctx) {
        // awesome code here
    }
}
```
The parameter of this method is a `SchedulableContext` object. After a class has been scheduled, a CronTrigger object is created that represents the scheduled job. It provides a getTriggerId() method that returns the ID of a CronTrigger API object.

##### Sample Code
This class queries for open opportunities that should have closed by the current date, and creates a task on each one to remind the owner to update the opportunity.


```apex
public class RemindOpptyOwners implements Schedulable {
    public void execute(SchedulableContext ctx) {
        List<Opportunity> opptys = [SELECT Id, Name, OwnerId, CloseDate
            FROM Opportunity
            WHERE IsClosed = False AND
            CloseDate < TODAY];
        // Create a task for each opportunity in the list
        TaskUtils.remindOwners(opptys);
    }
}
```

##### Using the System.Schedule Method
After you implement a class with the Schedulable interface, use the System.schedule() method to execute it. The System.schedule() method uses the user's timezone for the basis of all schedules, but runs in system mode—all classes are executed, whether or not the user has permission to execute the class.

The `System.schedule()` method takes three arguments: a name for the job, a CRON expression used to represent the time and date the job is scheduled to run, and an instance of a class that implements the Schedulable interface.

```apex
RemindOpptyOwners reminder = new RemindOpptyOwners();
// Seconds Minutes Hours Day_of_month Month Day_of_week optional_year
String sch = '20 30 8 10 2 ?';
String jobID = System.schedule('Remind Opp Owners', sch, reminder);
```
##### Testing Scheduled Apex
```apex
@IsTest
private class RemindOppyOwnersTest {
    // Dummy CRON expression: midnight on March 15.
    // Because this is a test, job executes
    // immediately after Test.stopTest().
    public static String CRON_EXP = '0 0 0 15 3 ? 2042';
    @IsTest
    static void testScheduledJob() {
        // Create some out of date Opportunity records
        List<Opportunity> opptys = new List<Opportunity>();
        Date closeDate = Date.today().addDays(-7);
        for (Integer i=0; i<10; i++) {
            Opportunity o = new Opportunity(
                Name = 'Opportunity ' + i,
                CloseDate = closeDate,
                StageName = 'Prospecting'
            );
            opptys.add(o);
        }
        insert opptys;
        // Get the IDs of the opportunities we just inserted
        Map<Id, Opportunity> opptyMap = new Map<Id, Opportunity>(opptys);
        List<Id> opptyIds = new List<Id>(opptyMap.keySet());
        Test.startTest();
        // Schedule the test job
        String jobId = System.schedule('ScheduledApexTest',
            CRON_EXP,
            new RemindOpptyOwners());
        // Verify the scheduled job has not run yet.
        List<Task> lt = [SELECT Id
            FROM Task
            WHERE WhatId IN :opptyIds];
        System.assertEquals(0, lt.size(), 'Tasks exist before job has run');
        // Stopping the test will run the job synchronously
        Test.stopTest();
        // Now that the scheduled job has executed,
        // check that our tasks were created
        lt = [SELECT Id
            FROM Task
            WHERE WhatId IN :opptyIds];
        System.assertEquals(opptyIds.size(),
            lt.size(),
            'Tasks were not created');
    }
}
```
##### Things to Remember
- You can only have 100 scheduled Apex jobs at one time and there are maximum number of scheduled Apex executions per a 24-hour period
- Use extreme care if you’re planning to schedule a class from a trigger. You must be able to guarantee that the trigger won’t add more scheduled jobs than the limit.
- Synchronous Web service callouts are not supported from scheduled Apex. To be able to make callouts, make an asynchronous callout by placing the callout in a method annotated with @future(callout=true) and call this method from scheduled Apex. However, if your scheduled Apex executes a batch job, callouts are supported from the batch class.

##### Challenge: Create an Apex class that uses Scheduled Apex to update Lead records.
Create an Apex class that implements the Schedulable interface to update Lead records with a specific LeadSource. (This is very similar to what you did for Batch Apex.)

**Create an Apex class:**
- Name: DailyLeadProcessor
- Interface: Schedulable
- The execute method must find the first 200 Lead records with a blank LeadSource field and update them with the LeadSource value of Dreamforce
**Create an Apex test class:**
- Name: DailyLeadProcessorTest
- In the test class, insert 200 Lead records, schedule the DailyLeadProcessor class to run and test that all Lead records were updated correctly
- The unit tests must cover all lines of code included in the DailyLeadProcessor class, resulting in 100% code coverage.


All can be monitored
https://trailhead.salesforce.com/content/learn/modules/asynchronous_apex/async_apex_monitoring

