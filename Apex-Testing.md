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