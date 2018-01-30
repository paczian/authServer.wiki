The basic action is defined by the action parameter. The different actions are described below.

## Registration

### register_application
**input**
* _url_ - url of the target application
* _application_ - name of the target application

**output**

HTML page including the application secret required for the application to initiate the oAuth protocol

### register_user
**input**
* _username_ - full name of the user
* _email_ - email address of the user
* _login_ - required only if the authServer is not set to EMAIL_IS_LOGIN
* _password_ - password chosen by the user
* _password_two_ - password verification
* _token_ - this is a token from a permission share that can be picked up along with the user registration

**output**

HTML showing the success / error status of the request

### verify
**input**
* _login_ - login of the user to confirm an email address
* _id_ - token previously sent to the email address used to confirm the email is valid

## oAuth2 Protocol

### dialog
**input**
* _client_id_ - application name as registered with the authServer
* _redirect_url_ - application auth client url as registered with the authServer

**output**

This will prompt a login screen if the user is not logged in. If the user is logged in an has not accepted the application, it will show an accept request. If there is a user that has accepted the application this will redirect to the applicatoni auth client url and pass a the parameter _code_ with a code required to further the oAuth2 process. In an error case this will return a JSON object containing an _ERROR_ field specifying the error.

### token
**input**
* _client_id_ - application name as registered with the authServer
* _client_secret_ - application secret received when registering the application at the authServer
* _code_ - code given to the callback url during the dialog part of the oAuth protocol

**output**

Returns a JSON object with a _token_ field that contains the token to request the user data. In an error case this will return a JSON object containing an _ERROR_ field specifying the error.

### data
**input**
* _access_token_ - token received in the token part of the oAuth protocol

**output**

Returns a JSON object containing the fields
* _login_
* _name_
* _email_
* _admin_
* _token_
In an error case this will return a JSON object containing an _ERROR_ field specifying the error.

## Generic

### user_details
**output**

Returns HTML with the login, token, name and email of the currently logged in user identified by the cookie.

### commandline login
The commandline login does not require an action parameter.
**input**
* _login_ - the user login
* _pass_ - the user password
* _cmd_ - this must be true to indicate a command-line login versus a website login

**output**

Returns a JSON object with the token attribute whose value is the access token of the user.

## Admin functions
All admin functions require the use of an access_token that specifies a user with the admin attribute. If there is no auth_token or the user is not an admin, the return is a JSON object with an _ERROR_ field specifying the error.

### users
Returns a list of all users. The return format is as follows
```javascript
 {"ERROR": false,
  "columns": ["login","name","email","admin","confirmed","date"],
  "data": [ USERDATA ] }
```

### impersonate
**input**
* _login_ - login of the user to impersonate

**output**

JSON object where the data attribute contains an object with the details of the user to be impersonated:
* _login_ - login of the user
* _name_ - full name of the user
* _email_ - email address of the user
* _admin_ - boolean whether the user is an admin
* _token_ - access_token of the user

### reconfirm
This will send a new confirm email message to a registered user that has not yet confirmed the email address. This can also be used if something got messed up during the previous email confirmation.
**input**
* _login_ - login of the user to impersonate

**output**

JSON object with an _ERROR_ and a _message_ attribute where the message contains a text including the email address of the recipient.

## Permission management

### rights
If the user is not an administrator this will return their permissions. If the user is an admin this will return the permissions of all users. The out is a JSON object of the following structure:
```javascript
{ "ERROR": false,
  "columns": [ "type", "item", "edit", "view", "owner", "users" ],
  "data": [
      ROWS OF USER PERMISSION DATA
  ]
```

### modrights
Creates, deletes or modifies permissions to a list of items.
**input**
* _scope_ - for existing users the permission will be granted immediately. A notification email will be sent out to the user.
* _email_ - if this is an existing user, permissions will be granted immediately. A notification email will be sent out to the user. If the email does not exist in the system, a sharing token will be generated and sent to the email address with a link to a claim token page where it can be claimed with an existing or newly created account.
* _type_ - type attribute of the permission
* _item_ - list of items to create/delete/modify permission for
* _add_ - set this to true if the permission is to be created
* _del_ - set this to true if the permission is to be deleted
* _edit_ - boolean whether the scope should have edit permissions
* _view_ - boolean whether the scope should have view permissions
* _owner_ - boolean whether the scope should have owner privileges

**output**

Returns a JSON object with _ERROR_ and _data_ attributes where the data attribute contains the success message.

### modscope
Creates or deletes a scope. Scopes is a many to many relation between users and rights.
**input**
* _user_ - login of the user to create /delete the scope for
* _name_ - name of the scope to create / delete
* _del_ - set this to true if the scope is to be deleted, if not set or false the scope will be added.

**output**

Returns a JSON object with _ERROR_ and _data_ attributes where the data attribute contains the success message.

### claim
**input**
* _token_ - the token connected to the permission that was shared

**output**

Returns HTML that offers options to claim the permission. This can be claimed with an existing account or a new one.