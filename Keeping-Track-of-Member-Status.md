As officers of ACM, we want to be able to grab data from the database and show officers what's up with their organization. This has been a weak point in ACM. We have never been able to effectively keep track of the students that have paid, whether or not they are graduated or whatever.

# Requirements
- Need to be able to see all paying members of ACM
> "Show me all the members that have paid this semester"

- Need to reset the status of all paying members of ACM. That way we can reset every sem/year and keep track of who has paid
> "We just started Fall 2020, we need to reset the database so we can collect dues again"

- Hold statistics for the amount of people who have paid dues in any semester
> "Show me the people paid dues in Spring 2019 and Fall 2017"

- Should be able to set the paid status of a student to either false or true
> "John just paid dues for Fall 2019, let's record it"

- Should be able to provide a way to email these groups of people
  - All students that are signed up 
  - All paying members
  - All non-paying members
  - Officers
- Make sure to check whether or not the TTU domain will actually let you send mass emails to it from a non-ttu domain email. We have had troubles sending out mass emails due to Gmails limit of 500. That was a while ago. Make sure to cover your edge cases. We will be sending mass emails twice a week

> "I need to remind non-paying members to pay their dues"

> "I need to tell paying members about this cool company that is looking for resumes'

> "I need to tell all the members about our General Meetings"

- Need to implement a VERY secure authentication system. Only officers should be able to use it and once they are no longer officers, they need to be unauthenticated. May want to checkout [Google Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2&hl=en_US)
> "We have a new treasurer and we need to get him up to speed with the Control Panel"