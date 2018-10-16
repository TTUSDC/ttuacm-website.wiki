# Target Functionality/Responsibility
Handles Authentication for the user, whether it another function that needs credentials or a user that needs access to their information.

**Examples of the use of this service include...**
- Registration and login
- Handling OAuth2 for Google Contacts, Calendar and Login
- Changing the user's passwords

# Working on...
Database restructuring. We don't want to expose sensitive data to the client. We want to put the user's email, password and tokens in the Auth Collection. We want the public information to be in the Profile Collection. We are also going to be putting priority on the email/notification service since that was hit the most in terms of the restructure.