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