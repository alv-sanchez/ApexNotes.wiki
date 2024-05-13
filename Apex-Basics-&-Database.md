# Apex Notes

## Create an Apex Class
Just keeping notes of apex


The code first sorts Accounts by the date that they were created on. It then grabs the five oldest records. It uses the SOQL query language (line 4) to do the querying and sorting. It then iterates through each Account record to update the Description field. Finally, it updates the Account records by using the Apex Data Manipulation Language (DML). If you're familiar with Java and C#, you'll notice a lot of similarities in the syntax


```apex
public class OlderAccountsUtility {
      public static void updateOlderAccounts() {
      // Get the 5 oldest accounts
      Account[] oldAccounts = [SELECT Id, Description FROM Account ORDER BY CreatedDate ASC LIMIT 5];
      // loop through them and update the Description field
      for (Account acct : oldAccounts) {
          acct.Description = 'Heritage Account';
      }
      // save the change you made
      update oldAccounts;
    }
}
```

To execute it:
```apex
OlderAccountsUtility.updateOlderAccounts();
```

Congratulations! You've created your first Apex class that has code to retrieve Account records and logic to iterate over a list of Account records and update the **Description field**. As you can see, it's easy to manipulate records and data using Apex.

![Screenshot 2024-04-26 at 4 39 08 PM](https://github.com/alv-sanchez/ApexNotes/assets/166653504/1bb6cbc1-bfe5-4c5e-a6c6-a73da48c36a6)

## Apex Collections: List
```apex
String[] colors = new List<String>();
```

Adding to list
```apex
// Create a list and add elements to it in one step
List<String> colors = new List<String> { 'red', 'green', 'blue' };
// Add elements to a list after it has been created
List<String> moreColors = new List<String>();
moreColors.add('orange');
moreColors.add('purple');
```

Getting from list
```apex
// Get elements from a list
String color1 = moreColors.get(0);
String color2 = moreColors[0];
System.assertEquals(color1, color2);
// Iterate over a list to read elements
for(Integer i=0;i<colors.size();i++) {
    // Write value to the debug log
    System.debug(colors[i]);
}
```

The EmailManager class has a public method (sendMail()) that sends email and uses built-in Messaging methods of the Apex class library. Also, this class has a private helper method (inspectResults()), which can’t be called externally because it is private but is used only within the class. This helper method inspects the results of the email send call and is called by sendMail().

```apex
public class EmailManager {
    // Public method
    public static void sendMail(String address, String subject, String body) {
        // Create an email message object
        Messaging.SingleEmailMessage mail = new Messaging.SingleEmailMessage();
        String[] toAddresses = new String[] {address};
        mail.setToAddresses(toAddresses);
        mail.setSubject(subject);
        mail.setPlainTextBody(body);
        // Pass this email message to the built-in sendEmail method 
        // of the Messaging class
        Messaging.SendEmailResult[] results = Messaging.sendEmail(
                                 new Messaging.SingleEmailMessage[] { mail });
        // Call a helper method to inspect the returned results
        inspectResults(results);
    }
    // Helper method
    private static Boolean inspectResults(Messaging.SendEmailResult[] results) {
        Boolean sendResult = true;
        // sendEmail returns an array of result objects.
        // Iterate through the list to inspect results. 
        // In this class, the methods send only one email, 
        // so we should have only one result.
        for (Messaging.SendEmailResult res : results) {
            if (res.isSuccess()) {
                System.debug('Email sent successfully');
            }
            else {
                sendResult = false;
                System.debug('The following errors occurred: ' + res.getErrors());                 
            }
        }
        return sendResult;
    }
}
```
call method
```apex
EmailManager em = new EmailManager();
em.sendMail('Your email address', 'Trailhead Tutorial', '123 body');
```

### Assignment 1
Create an Apex class with a method that returns a list of formatted strings. The length of the list is determined by an integer parameter. You can also use an array if you prefer, but these instructions assume you’re using a list.

```apex

public class StringArrayTest {
// The method must return a list of strings. Each element in the list must // have the format Test n, where n is the index of the current string in // the list. For example, if the input is 3, then the output should be 
// ['Test 0', 'Test 1', 'Test 2']. Remember that in Apex, the index 
// position of the first element in a list is always 0.
    public static String[] generateStringArray (Integer index){
        String [] arrayStrings = new String[] {};
        for (Integer x=0; x<index; x++){
            arrayStrings.add('Test '+x);
            System.debug(arrayStrings[x]);
        }
        return arrayStrings;
    }
}
```
executing it
```apex
StringArrayTest.generateStringArray(5);
```

### Making a class object (sObject)
Creating the account sObject 
```apex
Account acct = new Account(Name='Ohanafy', Phone='(415)555-1212', NumberOfEmployees=100);
// OR 
Account acct2 = new Account();
acct2.Name = 'Acme';
acct2.Phone = '(415)555-1212';
// DML
insert acct2;
```

### Fetching existing object and modifying it
```apex
Account acct3 = [select id, name, phone from Account where Name = 'Edge Communications'];
acct3.phone = '(999)999-9999';
// saving changes
update acct3; 
```

### Work with the Generic sObject Data Type
- Cast Generic sObjects to Specific sObject Types
```apex
sObject sobj1 = new Account(Name='Trailhead');
sObject sobj2 = new Book__c(Name='Workbook 1');
```
- Cast a generic sObject to an Account
The fields of a generic sObject can be accessed only through the put() and get() methods.
```apex
Account acct = (Account)myGenericSObject;
// Now, you can use the dot notation to access fields on Account
String name = acct.Name;
String phone = acct.Phone;
```

### DML Statements
```
insert
update
upsert
delete
undelete
merge
```

deleting a object
```apex
// finding the query
Account acct3 = [select id, name, phone from Account where Name = 'Ohanafy'];
// deleting the query
delete acct3; // it deletes the whole object
```
undelete a object
```apex
// finding the query
Account acct3 = [select id, name, phone from Account where Name = 'Ohanafy' ALL ROWS]; // need ALL ROWS
// un-deleting the query
undelete acct3; 
```

### Bulk DML 'Data Manipulation Language' (Inserting more than one object)

This example inserts contacts in bulk by inserting a list of contacts in one call. The sample then updates those contacts in bulk too.
```apex
// Create a list of contacts
List<Contact> conList = new List<Contact> {
    new Contact(FirstName='Joe',LastName='Smith',Department='Finance'),
        new Contact(FirstName='Kathy',LastName='Smith',Department='Technology'),
        new Contact(FirstName='Caroline',LastName='Roth',Department='Finance'),
        new Contact(FirstName='Kim',LastName='Shain',Department='Education')};
// Bulk insert all contacts with one DML call
insert conList;
// List to hold the new contacts to update
List<Contact> listToUpdate = new List<Contact>();
// Iterate through the list and add a title only
//   if the department is Finance
for(Contact con : conList) {
    if (con.Department == 'Finance') {
        con.Title = 'Financial analyst';
        // Add updated contact sObject to the list.
        listToUpdate.add(con);
    }
}
// Bulk update all contacts with one DML call
update listToUpdate;
```
### Upsert
Upsert uses the sObject record's primary key (the ID), an idLookup field, or an external ID field to determine whether it should create a new record or update an existing one:
josh, kathy will be added (josh will not be a duplicate because the upsert operation found the existing record and updated it instead of creating a new contact )
```apex
// Insert the Josh contact
Contact josh = new Contact(FirstName='Josh',LastName='Kaplan',Department='Finance');       
insert josh;
//   Josh's record has been inserted
//   so the variable josh has now an ID
//   which will be used to match the records by upsert
josh.Description = 'Josh\'s record has been updated by the upsert operation.';
// Create the Kathy contact, but don't persist it in the database
Contact kathy = new Contact(FirstName='Kathy',LastName='Brown',Department='Technology');
// List to hold the new contacts to upsert
List<Contact> contacts = new List<Contact> { josh, kathy };
// Call upsert
upsert contacts;
// Result: Josh is updated and Kathy is created.
```
another example
- Your org will have only one Jane Smith contact with the updated description.
```apex
Contact jane = new Contact(FirstName='Jane',
                         LastName='Smith',
                         Email='jane.smith@example.com',
                         Description='Contact of the day');
insert jane;
// 1. Upsert using an idLookup field
// Create a second sObject variable.
// This variable doesn’t have any ID set.
Contact jane2 = new Contact(FirstName='Jane',
                         LastName='Smith',  
                         Email='jane.smith@example.com',
                         Description='Prefers to be contacted by email.');
// Upsert the contact by using the idLookup field for matching.
upsert jane2 Contact.fields.Email;
// Verify that the contact has been updated
System.assertEquals('Prefers to be contacted by email.',
                   [SELECT Description FROM Contact WHERE Id=:jane.Id].Description);
```
### Deleting Records
```apex
Contact[] contactsDel = [SELECT Id FROM Contact WHERE LastName='Smith']; 
delete contactsDel;
// deleting contacts where first name is like jimmy
Contact[] contactsDel = [SELECT Id FROM Contact WHERE FirstName LIKE 'Jimmy']; 
delete contactsDel;
```

### DML Statement Exceptions
When you want operations to partially succeed
```apex
try {
    // This causes an exception because 
    //   the required Name field is not provided.
    Account acct = new Account();
    // Insert the account 
    insert acct;
} catch (DmlException e) {
    System.debug('A DML exception has occurred: ' +
                e.getMessage());
}
```

### Database Methods
- Database methods have an optional allOrNone parameter that allows you to specify whether the operation should partially succeed ***unlike DML***
```
Database.insert()
Database.update()
Database.upsert()
Database.delete()
Database.undelete()
Database.merge()
```
***false*** to indicate it can fail in attempt to inserting data and still insert the working data
```apex
Database.insert(recordList, false);
```
- The Database methods return result objects containing success or failure information for each record. 
```apex
Database.SaveResult[] results = Database.insert(recordList, false);
```

- Inserting records with partial success
```apex
// Create a list of contacts
List<Contact> conList = new List<Contact> {
        new Contact(FirstName='Joe',LastName='Smith',Department='Finance'),
        new Contact(FirstName='Kathy',LastName='Smith',Department='Technology'),
        new Contact(FirstName='Caroline',LastName='Roth',Department='Finance'),
        new Contact()};
// Bulk insert all contacts with one DML call
Database.SaveResult[] srList = Database.insert(conList, false);
// Iterate through each returned result
for (Database.SaveResult sr : srList) {
    if (sr.isSuccess()) {
        // Operation was successful, so get the ID of the record that was processed
        System.debug('Successfully inserted contact. Contact ID: ' + sr.getId());
    } else {
        // Operation failed, so get all errors
        for(Database.Error err : sr.getErrors()) {
            System.debug('The following error has occurred.');
            System.debug(err.getStatusCode() + ': ' + err.getMessage());
            System.debug('Contact fields that affected this error: ' + err.getFields());
	 }
    }
}
```

### Working with related records
```apex
Account acct = new Account(Name='SFDC Account');
insert acct;
// Once the account is inserted, the sObject will be 
// populated with an ID.
// Get this ID.
ID acctID = acct.ID;
// Add a contact to this account.
Contact mario = new Contact(
    FirstName='Mario',
    LastName='Ruiz',
    Phone='415.555.1212',
    AccountId=acctID);
insert mario;
```
A new account (SFDC Account) has been created and has the Mario Ruiz contact in the account’s Contacts related list.

- Update Related Records
```apex
// Query for the contact, which has been associated with an account.
Contact queriedContact = [SELECT Account.Name 
                          FROM Contact 
                          WHERE FirstName = 'Mario' AND LastName='Ruiz'
                          LIMIT 1];
// Update the contact's phone number
queriedContact.Phone = '(415)555-1213';
// Update the related account industry
queriedContact.Account.Industry = 'Technology';
// Make two separate calls 
// 1. This call is to update the contact's phone.
update queriedContact;
// 2. This call is to update the related account's Industry field.
update queriedContact.Account; 
```
- Delete Related Records
```apex 
Account[] queriedAccounts = [SELECT Id FROM Account WHERE Name='SFDC Account'];
delete queriedAccounts;
```

### Assignment 2
Create an Apex class that inserts a new account named after an incoming parameter. If the account is successfully inserted, the method should return the account record. If a DML exception occurs, the method should return null.
```apex
public class AccountHandler{
      public static Account insertNewAccount(String Acctname) {
          Account acct = new Account();
          try {
      		acct.Name = Acctname;
    		insert acct;   
                return acct;  
          } catch (DmlException e) {
    		System.debug('A exception has occurred: ' +
            e.getMessage());
    		return null;
		  }

      }
}
```

### Writing SOQL Queries
Almost like a question to get a answer

- To include SOQL queries within your apex code, wrap the SOQL statement within ***square brackets*** and assign the return value to an array of sObjects
```apex
Account[] accts = [SELECT Name,Phone FROM Account];
```
Prerequisites
```apex
// Add account and related contact
Account acct = new Account(
    Name='SFDC Computing',
    Phone='(415)555-1212',
    NumberOfEmployees=50,
    BillingCity='San Francisco');
insert acct;
// Once the account is inserted, the sObject will be 
// populated with an ID.
// Get this ID.
ID acctID = acct.ID;
// Add a contact to this account.
Contact con = new Contact(
    FirstName='Carol',
    LastName='Ruiz',
    Phone='(415)555-1212',
    Department='Wingo',
    AccountId=acctID);
insert con;
// Add account with no contact
Account acct2 = new Account(
    Name='The SFDC Query Man',
    Phone='(310)555-1213',
    NumberOfEmployees=50,
    BillingCity='Los Angeles',
    Description='Expert in wing technologies.');
insert acct2;
```

#### Filter Query Results with Conditions (examples)
```SQL
SELECT Name,Phone FROM Account WHERE Name='SFDC Computing'
SELECT Name,Phone FROM Account WHERE (Name='SFDC Computing' AND NumberOfEmployees>25)
SELECT Name,Phone FROM Account WHERE (Name='SFDC Computing' OR (NumberOfEmployees>25 AND BillingCity='Los Angeles'))
```

- Order Query Results
```SQL
SELECT Name,Phone FROM Account ORDER BY Name
SELECT Name,Phone FROM Account ORDER BY Name ASC
SELECT Name,Phone FROM Account ORDER BY Name DESC
```
- Limiting the number of item returns
```SQL
Account oneAccountOnly = [SELECT Name,Phone FROM Account LIMIT 1];
```

#### Combining Everything (SOQL) 
the parenthesis add a 'conditional'
```SQL
SELECT Name,Phone FROM Account 
                   WHERE (Name = 'SFDC Computing' AND NumberOfEmployees>25)
                   ORDER BY Name
                   LIMIT 10
```

one sample account should be returned
```apex
Account[] accts = [SELECT Name,Phone FROM Account 
                   WHERE (Name='SFDC Computing' AND NumberOfEmployees>25)
                   ORDER BY Name
                   LIMIT 10];
System.debug(accts.size() + ' account(s) returned.');
// Write all account array info
System.debug(accts);
```

#### Access Variables in SOQL Queries
```apex
String targetDepartment = 'Wingo';
// Using targetDepartment variable
Contact[] techContacts = [SELECT FirstName,LastName 
                          FROM Contact WHERE Department=:targetDepartment];
```

-- To get child records related to a parent record, add an inner query for the child records.
```apex
SELECT Name, (SELECT LastName FROM Contacts) FROM Account WHERE Name = 'SFDC Computing'
```
--  SOQL query in Apex and shows hows to get the child records from the SOQL results by using the Contacts relationship name on the sObject.
```apex
Account[] acctsWithContacts = [SELECT Name, (SELECT FirstName,LastName FROM Contacts)
                               FROM Account 
                               WHERE Name = 'SFDC Computing'];
// Get child records
Contact[] cts = acctsWithContacts[0].Contacts;
System.debug('Name of first associated contact: ' 
             + cts[0].FirstName + ', ' + cts[0].LastName);
```
-- You can transverse a relationship from a child object (contact) to a field on its parent (Account.Name) by using dot notation.
```apex
Contact[] cts = [SELECT Account.Name FROM Contact 
                 WHERE FirstName = 'Carol' AND LastName='Ruiz'];
Contact carol = cts[0];
String acctName = carol.Account.Name;
System.debug('Carol\'s account name is ' + acctName);
```

#### Query Record in Batches By Using SOQL For Loops
```apex
for (variable_list : [soql_query]) {
    code_block
}
```
-- more examples
```apex
// create 3 new accounts
// create 3 new accounts
insert new Account[]{new Account(Name = 'for loop 1'), 
                     new Account(Name = 'for loop 2'), 
                     new Account(Name = 'for loop 3')};
// The sObject list format executes the for loop once per returned batch
// of records
Integer i=0;
Integer j=0;
for (Account[] tmp : [SELECT Id FROM Account WHERE Name LIKE 'for loop _']) {
    j = tmp.size();
    i++;
}
System.assertEquals(3, j); // The list should have contained the three accounts
                       // named 'yyy'
System.assertEquals(1, i); // Since a single batch can hold up to 200 records and,
                       // only three records should have been returned, the 
                       // loop should have executed only once
```

### Assignment 3
For this challenge, you will need to create a class that has a method accepting two strings. The method searches for contacts that have a last name matching the first string and a mailing postal code matching the second. It gets the ID and Name of those contacts and returns them.
- The Apex class must be called ContactSearch and be in the public scope
- The Apex class must have a public static method called searchForContacts
- The method must accept two incoming strings as parameters
- The method should then find any contact that has a last name matching the first string, and mailing postal code (API name: MailingPostalCode) matching the second string
- The method should finally return a list of Contact records of type List that includes the ID and Name fields
```apex
public class ContactSearch  {
      public static Contact[] searchForContacts  (String lastN1, String postalCode) {
      Contact[] contactsFound = [
          	            SELECT Id,Name
                            from Contact 
                            where LastName =: lastN1 
                            and MailingPostalCode =: postalCode
                           ];
      return contactsFound;
    }
}
```
### Write SOSL Queries
Salesforce Object Search Language (SOSL) is a salesforce search language that is used to perform text searches in records (For specific information).

- Uses ***FIND*** instead of ***SELECT*** and so on
```apex
List<List<SObject>> searchList = [FIND 'SFDC' IN ALL FIELDS 
                                  RETURNING Account(Name), 
                                  Contact(FirstName,LastName)];
```

Like SOQL, SOSL allows you to search your organizations records for specific information. Unlike SOQL, which can only query one standard or custom object at a time, a single SOSL query can search all objects

- Use SOQL to retrieve records for a single object
- Use SOSL to search fields across multiple objects. SOSL queries can search most text fields on an object.

#### Basic SOSL Syntax
This is the syntax of a basic SOSL query in Apex: 
```apex
FIND 'SearchQuery' [IN SearchGroup] [RETURNING ObjectsAndFields]
```
- In query editor and API, using ***{}***
```apex
FIND {SearchQuery} [IN SearchGroup] [RETURNING ObjectsAndFields]
```

This example shows how to run a SOSL query in Apex. First, the variable ***soslFindClause***  is assigned the search query, which consists of two terms (Wingo and SFDC) combined by the ****OR**** logical operator. The SOSL query references this local variable by preceding it with a colon, also called binding. The resulting SOSL query searches for Wingo or SFDC in any field. This example returns all the sample accounts because they each have a field containing one of the words. The SOSL search results are returned in a list of lists. Each list contains an array of the returned records. In this case, the list has two elements. At index 0, the list contains the array of accounts. At index 1, the list contains the array of contacts.

```apex
String soslFindClause = 'Wingo OR SFDC';
List<List<sObject>> searchList = [FIND :soslFindClause IN ALL FIELDS
                    RETURNING Account(Name),Contact(FirstName,LastName,Department)];
Account[] searchAccounts = (Account[])searchList[0]; //based on parameter order
Contact[] searchContacts = (Contact[])searchList[1];
System.debug('Found the following accounts.');
for (Account a : searchAccounts) {
    System.debug(a.Name);
}
System.debug('Found the following contacts.');
for (Contact c : searchContacts) {
    System.debug(c.LastName + ', ' + c.FirstName);
}
```

You can filter, reorder, and limit the returned results of a SOSL query. Because SOSL queries can return multiple sObjects, those filters are applied within each sObject inside the ***RETURNING*** clause.

### Apex Triggers

#### Trigger Syntax
A trigger definition starts with the ***trigger*** keyword. It is then followed by the name of the trigger, the Salesforce object that the trigger is associated with, and the conditions under which it fires. A trigger has the following syntax
```apex 
trigger TriggerName on ObjectName (trigger_events) {
   code_block
}
```

To execute a trigger before or after insert, update, delete, and undelete operations, specify multiple trigger events in a comma-separated list. 

These are the following events
- before insert
- before update
- before delete
- after insert
- after update
- after delete
- after undelete

#### Trigger Example
```apex 
trigger HelloWorldTrigger on Account (before insert) {
	System.debug('Hello World!');
}
```
#### Tiggers vs. Process Builder
<img width="479" alt="Screenshot 2024-05-13 at 1 34 47 PM" src="https://github.com/alv-sanchez/ApexNotes/assets/166653504/bc2c183c-77ef-44c1-b45d-1f1a41f812ac">

#### Types of Triggers
- Before Triggers: are used to update or validate record values before they are saved to the database
- After Triggers: are used to access fields values that are set by the system (such as a record's *Id* or *LastModifiedDate* field) and to affect changes in other records. The records that fire the *after trigger* are read-only.

#### Using Context Variables
- ***Trigger.New*** contains all the records that were insert or update triggers. ***Trigger.New***, can contain only one record or multiple records
- ***Trigger.Old*** provides the old version of sObjects before they updated in update triggers, or a list of deleted sObjects in delete triggers.

```apex 
trigger HelloWorldTrigger on Account (before insert) {
    for(Account a : Trigger.new) {
        a.Description = 'New description';
    }
}
```
or
```apex
trigger ContextExampleTrigger on Account (before insert, after insert, after delete) {
    if (Trigger.isInsert) {
        if (Trigger.isBefore) {
            // Process before insert
        } else if (Trigger.isAfter) {
            // Process after insert
        }
    }
    else if (Trigger.isDelete) {
        // Process after delete
    }
}
```
The following table is a comprehensive list of all context variables available for triggers.
[Comprehensive list of all context variables ](https://trailhead.salesforce.com/content/learn/modules/apex_triggers/apex_triggers_intro)

#### Calling a Class Method from a Trigger

```apex
trigger ExampleTrigger on Contact (after insert, after delete) {
    if (Trigger.isInsert) {
        Integer recordCount = Trigger.new.size(); 
        // Call a utility method from another class
        EmailManager.sendMail('alvarosanchez9261@gmail.com', 'Trailhead Trigger Tutorial',
                              recordCount + ' contact(s) were inserted.');
    }
    else if (Trigger.isDelete) {
        Integer recordCount = Trigger.new.size(); 
        // Call a utility method from another class
        EmailManager.sendMail('alvarosanchez9261@gmail.com', 'Trailhead Trigger Tutorial',
                              recordCount + ' contact(s) were deleted.');
    }
}
```

#### Adding Related Records 
This trigger adds a related opportunity for each new or updated account if no opportunity is already associated with the account. The trigger first performs a SOQL query to get all child opportunities for the accounts that the trigger fired on. Next, the trigger iterates over the list of sObjects in *Trigger.new* to get each account sObject. If the account doesn’t have any related opportunity sObjects, the for loop creates one. If the trigger created any new opportunities, the final statement inserts them.
```apex
trigger AddRelatedRecord on Account(after insert, after update) {
    List<Opportunity> oppList = new List<Opportunity>();
    // Get the related opportunities for the accounts in this trigger
    Map<Id,Account> acctsWithOpps = new Map<Id,Account>(
        [SELECT Id,(SELECT Id FROM Opportunities) FROM Account WHERE Id IN :Trigger.new]);
    // Add an opportunity for each account if it doesn't already have one.
    // Iterate through each account.
    for(Account a : Trigger.new) {
        System.debug('acctsWithOpps.get(a.Id).Opportunities.size()=' + 
        acctsWithOpps.get(a.Id).Opportunities.size());
        // Check if the account already has a related opportunity.
        if (acctsWithOpps.get(a.Id).Opportunities.size() == 0) {
            // If it doesn't, add a default opportunity
            oppList.add(new Opportunity(Name=a.Name + ' Opportunity',
                                        StageName='Prospecting',
                                        CloseDate=System.today().addMonths(1),
                                        AccountId=a.Id));
        }
    }
    if (oppList.size() > 0) {
        insert oppList;
    }
}
```
#### Using Trigger Exceptions and Displaying ERRORS in UI
To prevent saving records in a trigger, call the *addError()* method on the sObject in question. The *addError* method throws a fatal error inside a trigger. The error message is displayed in the users interface and is logged

The following trigger prevents the deletion of an account if it has related opportunities. By default, deleting an account causes a cascade delete of all its related records. This trigger prevents the cascade delete of opportunities.

```apex
trigger AccountDeletion on Account (before delete) {
    // Prevent the deletion of accounts if they have related opportunities.
    for (Account a : [SELECT Id FROM Account
                     WHERE Id IN (SELECT AccountId FROM Opportunity) AND
                     Id IN :Trigger.old]) {
        Trigger.oldMap.get(a.Id).addError(
            'Cannot delete account with related opportunities.');
    }
}
```

#### Triggers and Callouts (Async)
Apex allows you to make calls to and integrate your Apex code with external Web Services. Apex calls to external Web Services are referred to as callouts. When making a callout from a trigger, the callout must be done asynchronously so that the trigger process doesn’t block you from working while waiting for the external service's response.

```apex
public class CalloutClass {
    @future(callout=true)
    public static void makeCallout() {
        HttpRequest request = new HttpRequest();
        // Set the endpoint URL.
        String endpoint = 'http://yourHost/yourService';
        request.setEndPoint(endpoint);
        // Set the HTTP verb to GET.
        request.setMethod('GET');
        // Send the HTTP request and get the response.
        HttpResponse response = new HTTP().send(request);
    }
}
```
trigger call
```apex
trigger CalloutTrigger on Account (before insert, before update) {
    CalloutClass.makeCallout();
}
```

##### Create an Apex trigger 
Create an Apex trigger that sets an account’s Shipping Postal Code to match the Billing Postal Code if the Match Billing Address option is selected. Fire the trigger before inserting an account or updating an account.

Create an Apex trigger:
- Name: AccountAddressTrigger
- Object: Account
- Events: before insert and before update
- Condition: Match Billing Address is true
- Operation: set the Shipping Postal Code to match the Billing Postal Code

```apex
trigger AccountAddressTrigger on Account (before insert, before update) {
    
    // Iterate through each account.
    for (Account a:Trigger.New){
        if (a.Match_Billing_Address__c){
            a.ShippingPostalCode = a.BillingPostalCode;
        }
    }
}
```

### Bulk Apex Triggers

Apex triggers are optimized to operate in bulk. ***We recommend using bulk design patterns for processing records in triggers***. When you use bulk design patterns, your triggers have better performance, consume less server resources, and are less likely to exceed platform limits.

The following trigger (MyTriggerNotBulk) assumes that only one record caused the trigger to fire. This trigger doesn’t work on a full record set when multiple records are inserted in the same transaction. 

```apex
trigger MyTriggerNotBulk on Account(before insert) {
    Account a = Trigger.new[0];
    a.Description = 'New description';
}
```
This example (MyTriggerBulk) is a modified version of MyTriggerNotBulk. It uses a for loop to iterate over all available sObjects. This loop works if Trigger.new contains one sObject or many sObjects.

```apex
trigger MyTriggerBulk on Account(before insert) {
    for(Account a : Trigger.new) {
        a.Description = 'New description';
    }
}
```

#### Performing Bulk SOQL

SOQL queries can be powerful. You can retrieve related records and checks a combination of multiple conditions in one query. By using SOQL features, you can write less code and make fewer queries to the database. Making fewer database queries helps you avoid hitting query limits, which are 100 SOQL queries for synchronous Apex or 200 for asynchronous Apex.

***The following trigger (SoqlTriggerNotBulk) shows a SOQL query pattern to avoid***. The example makes a SOQL query inside a for loop to get the related opportunities for each account, which runs once for each Account sObject in Trigger.new. If you have a large list of accounts, a SOQL query inside a for loop could result in too many SOQL queries.

```apex
trigger SoqlTriggerNotBulk on Account(after update) {
    // Not Bulk because of for loop
    for(Account a : Trigger.new) {
        // Get child records for each account
        // Inefficient SOQL query as it runs once for each account!
        Opportunity[] opps = [SELECT Id,Name,CloseDate
                             FROM Opportunity WHERE AccountId=:a.Id];
        // Do some other processing
    }
}
```
The SOQL query does the heavy lifting and is called once outside the main loop
- The SOQL query uses an inner query—(```SELECT Id FROM Opportunities```)—to get related opportunities of accounts.
- The SOQL query is connected to the trigger context records by using the ```IN``` clause and binding the ```Trigger.new``` variable in the ```WHERE``` clause—```WHERE Id IN :Trigger.new```. This ```WHERE``` condition filters the accounts to only those records that fired this trigger.

After the records and their related records are obtained, the ```for``` loop iterates over the records of interest by using the collection variable—in this case, ```acctsWithOpps```. The collection variable holds the results of the SOQL query. That way, the for loop iterates only over the records we want to operate on. Because the related records are already obtained, no further queries are needed within the loop to get those records.

```apex
trigger SoqlTriggerBulk on Account(after update) {
    // Perform SOQL query once.
    // Get the accounts and their related opportunities.
    List<Account> acctsWithOpps =
        [SELECT Id,(SELECT Id,Name,CloseDate FROM Opportunities)
         FROM Account WHERE Id IN :Trigger.new];
    // Iterate over the returned accounts
    for(Account a : acctsWithOpps) {
        Opportunity[] relatedOpps = a.Opportunities;
        // Do some other processing
    }
}
```
Alternatively, if you don’t need the account parent records, you can retrieve only the opportunities that are related to the accounts within this trigger context
```apex
trigger SoqlTriggerBulk on Account(after update) {
    // Perform SOQL query once.
    // Get the related opportunities for the accounts in this trigger.
    List<Opportunity> relatedOpps = [SELECT Id,Name,CloseDate FROM Opportunity
        WHERE AccountId IN :Trigger.new];
    // Iterate over the related opportunities
    for(Opportunity opp : relatedOpps) {
        // Do some other processing
    }
}
```

You can reduce the previous example in size by combining the SOQL query with the for loop in one statement: the SOQL for loop. Here is another version of this bulk trigger using a SOQL for loop.
```apex
trigger SoqlTriggerBulk on Account(after update) {
    // Perform SOQL query once.
    // Get the related opportunities for the accounts in this trigger,
    // and iterate over those records.
    for(Opportunity opp : [SELECT Id,Name,CloseDate FROM Opportunity
        WHERE AccountId IN :Trigger.new]) {
        // Do some other processing
    }
}
```

#### Performing Bulk DML
This trigger (DmlTriggerNotBulk) performs an update call ***inside*** a for loop that iterates over related opportunities. If certain conditions are met, the trigger updates the opportunity description. In this example, the update statement is inefficiently called once for each opportunity. If a bulk account update operation fired the trigger, there can be many accounts. If each account has one or two opportunities, we can easily end up with over 150 opportunities. The DML statement limit is 150 calls.

```apex
trigger DmlTriggerNotBulk on Account(after update) {
    // Get the related opportunities for the accounts in this trigger.
    List<Opportunity> relatedOpps = [SELECT Id,Name,Probability FROM Opportunity
        WHERE AccountId IN :Trigger.new];
    // Iterate over the related opportunities
    for(Opportunity opp : relatedOpps) {
        // Update the description when probability is greater
        // than 50% but less than 100%
        if ((opp.Probability >= 50) && (opp.Probability < 100)) {
            opp.Description = 'New description for opportunity.';
            // Update once for each opportunity -- not efficient!
            update opp;
        }
    }
}
```

(DmlTriggerBulk) shows how to perform DML in bulk efficiently with only one DML call on a list of opportunities. The example adds the Opportunity sObject to update to a list of opportunities (oppsToUpdate) in the loop. Next, the trigger performs the DML call outside the loop on this list after all opportunities have been added to the list.

```apex
trigger DmlTriggerBulk on Account(after update) {
    // Get the related opportunities for the accounts in this trigger.
    List<Opportunity> relatedOpps = [SELECT Id,Name,Probability FROM Opportunity
        WHERE AccountId IN :Trigger.new];
    List<Opportunity> oppsToUpdate = new List<Opportunity>();
    // Iterate over the related opportunities
    for(Opportunity opp : relatedOpps) {
        // Update the description when probability is greater
        // than 50% but less than 100%
        if ((opp.Probability >= 50) && (opp.Probability < 100)) {
            opp.Description = 'New description for opportunity.';
            oppsToUpdate.add(opp);
        }
    }
    // Perform DML on a collection
    update oppsToUpdate;
}
```

#### Bulk Design Pattern in Action: Example of Getting Related Records

Let’s apply the design patterns you’ve learned by writing a trigger that accesses accounts’ related opportunities. Modify the trigger example from the previous unit for the AddRelatedRecord trigger.

First of all, newly-inserted accounts never have a default opportunity, so we definitely need to add one. But for updated accounts, we need to determine whether they have a related opportunity or not. So let’s separate how we process inserts and updates by using a switch statement on the Trigger.operationType context variable. And then keep track of the accounts we need to process with a toProcess variable. For example:

```apex
List<Account> toProcess = null;
switch on Trigger.operationType {
    when AFTER_INSERT {
        // do stuff
    }
    when AFTER_UPDATE {
        // do stuff
    }
}
```
For all account inserts, we simply assign the new accounts to the toProcess list:

```apex
when AFTER_INSERT {
     toProcess = Trigger.New;
}
```
For updates, we must figure out which existing accounts in this trigger don’t already have a related opportunity. Because this trigger is an after trigger, we can query the affected records from the database. Here’s the SOQL statement, the results of which we assign to the toProcess list. 
```apex
when AFTER_UPDATE {
     toProcess = [SELECT Id,Name FROM Account
                  WHERE Id IN :Trigger.New AND
                  Id NOT IN (SELECT AccountId FROM Opportunity WHERE AccountId in :Trigger.New)];
}
```

We now use a for loop to iterate through the toProcess list of accounts and add a related default opportunity to oppList. When we’re finished, we bulk add the list of opportunities using the insert DML statement.  Here’s how to create or update the complete trigger.

```apex
// New
trigger AddRelatedRecord on Account(after insert, after update) {
    List<Opportunity> oppList = new List<Opportunity>();
    // Add an opportunity for each account if it doesn't already have one.
    // Iterate over accounts that are in this trigger but that don't have opportunities.
    List<Account> toProcess = null;
    switch on Trigger.operationType {
        when AFTER_INSERT {
        // All inserted Accounts will need the Opportunity, so there is no need to perform the query
            toProcess = Trigger.New;
        }
        when AFTER_UPDATE {
            toProcess = [SELECT Id,Name FROM Account
                         WHERE Id IN :Trigger.New AND
                         Id NOT IN (SELECT AccountId FROM Opportunity WHERE AccountId in :Trigger.New)];
        }
    }
    for (Account a : toProcess) {
        // Add a default opportunity for this account
        oppList.add(new Opportunity(Name=a.Name + ' Opportunity',
                                    StageName='Prospecting',
                                    CloseDate=System.today().addMonths(1),
                                    AccountId=a.Id));
    }
    if (oppList.size() > 0) {
        insert oppList;
    }
}
```

#### Create a Bulk Apex trigger
- Create an Apex trigger:
- Name: ClosedOpportunityTrigger
- Object: Opportunity
- Events: after insert and after update
- Condition: Stage is Closed Won
- Operation: Create a task:
- Subject: Follow Up Test Task
- WhatId: the opportunity ID (associates the task with the opportunity)
- Bulkify the Apex trigger so that it can insert or update 200 or more opportunities

```apex
trigger ClosedOpportunityTrigger on Opportunity (after insert, after update) {
    List<Task> taskList = new List<Task>();
    
    for(Opportunity opp : Trigger.New) {
        if (opp.StageName == 'Closed Won'){
            taskList.add(new Task(
                Subject='Follow Up Test Task',
                WhatId = opp.Id));
        }
    }
    if(taskList.size() > 0) {
        insert taskList;
    }
}
```