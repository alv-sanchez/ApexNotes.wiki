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
