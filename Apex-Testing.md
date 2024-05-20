##### Challenge Create a Unit Test for a Simple Apex Class
- Create a simple Apex class to test if a date is within a proper range, and if not, returns a date that occurs at the end of the month within the range. You'll copy the code for the class from the Get Ready for the Hands-on Challenge section. Then write unit tests that achieve 100% code coverage.
**Create an Apex class:**
- Name: VerifyDate
- Code: Copy from Get Ready for the Hands-on Challenge section above
- Place the unit tests in a separate test class:
- Name: TestVerifyDate

```apex
@isTest
private  class TestVerifyDate {
    @isTest static void testWithin30Days () {
        Date returnDate = VerifyDate.CheckDates(date.valueOf('2020-02-14'), date.valueOf('2020-02-24'));
        // This should return Feb 24, 2020 because Feb 24, 2020 is WITHIN 30 days of Feb 14, 2020
        System.assertEquals(date.valueOf('2020-02-24'),returnDate);
    }
    @isTest static void testWithin30Days2 () {
        Date returnDate2 = VerifyDate.CheckDates(date.valueOf('2020-02-14'), date.valueOf('2020-03-24'));
        // This should return Feb 29, 2020 (end of month ) because Mar 24, 2020 is NOT WITHIN 30 days of Feb 14, 2020
        System.assertEquals(date.valueOf('2020-02-29'),returnDate2);
    }
    
}
```

##### Challenge: Create a Unit Test for a Simple Apex Trigger

In order to complete the hands-on challenge for this unit, you’ll need to create an Apex trigger on the Contact object named RestrictContactByName with the code below:

```apex
trigger RestrictContactByName on Contact (before insert, before update) {
  //check contacts prior to insert or update for invalid data
  for(Contact c : Trigger.New) {
    if(c.LastName == 'INVALIDNAME') {
      //invalidname is invalid
      c.AddError('The Last Name "'+c.LastName+'" is not allowed for DML');
    }
  }
}
```

Create a simple Apex trigger which blocks inserts and updates to any contact with a last name of 'INVALIDNAME'. You'll copy the code for the class from the Get Ready for the Hands-on Challenge section. Then write unit tests that achieve 100% code coverage.

- Create an Apex trigger on the Contact object
- Name: RestrictContactByName
- Code: Copy from Get Ready for the Hands-on Challenge section above
Place the unit tests in a separate test class
- Name: TestRestrictContactByName

```apex
@isTest
public class TestRestrictContactByName {
    @isTest
    static void createBadContact() {
        
        Contact c = new Contact(FirstName= 'John', LastName= 'INVALIDNAME' );
        
        Test.startTest();
        // to assert it
        Database.SaveResult result = Database.insert(c, false);
        Test.stopTest();
        
        
        System.assert(!result.isSuccess());
        
    }
    
}
```

##### Challenge: Create a Contact Test Factory

Create an Apex class that returns a list of contacts based on two incoming parameters: the number of contacts to generate and the last name, which is common to all contacts. Do not insert the generated contact records into the database.

Create an Apex class in the public scope
- Name: RandomContactFactory (without the @isTest annotation)
Use a Public Static Method to consistently generate contacts with unique first names based on the iterated number in the format Test 0, Test 1, and so on
- Method Name: generateRandomContacts (without the @isTest annotation)
- Parameter 1: An integer that controls the number of contacts being generated with unique first names, such as Test 0 and Test 1
- Parameter 2: A string containing the common last name of the contacts
- Return Type: List<Contact>

```apex
public class RandomContactFactory {
    public static List<Contact> generateRandomContacts(Integer numOfContacts, String lastName){
        
        List<Contact> contacts = new List<Contact>();
        
        for(Integer i=0;i<numOfContacts;i++){
            Contact c = new Contact(FirstName='Test ' + i, LastName=lastName);
            contacts.add(c);
        }
        system.debug(contacts);

        return contacts;
    }
}
```

to execute it
```apex
RandomContactFactory.generateRandomContacts(14, 'Jones');
```
