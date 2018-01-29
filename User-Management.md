The user management is currently being developed. Functionality for user registration is available on the home page of the authServer (oAuth.cgi) when called without parameters. The user registration needs to be activated in the configuration file

OAuthConfig.pm

in the cgi-bin directory of the authServer. The variable

_ALLOW_REGISTER_USER

needs to be set to 1. A user can view their account details by viewing the page

_oAuth.cgi?action=user_details_

There are some API functions for administrators to manage users, a delete and update function is under development. A list of all users can be retrieved via the URL

_oAuth.cgi?action=users_

and the email to confirm an email address can be resent via

_oAuth.cgi?action=resend&login=USER_LOGIN_

Both functions are described in detail on the [API page](API). A user interface for managing users is still under development.