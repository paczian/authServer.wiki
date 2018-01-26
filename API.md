The basic action is defined by the action parameter. The different actions are described below.

## Registration

### register_application
**input**
* _url_ - url of the target application
* _application_ - name of the target application

**output**
* HTML page including the application secret required for the application to initiate the oAuth protocol

### register_user
**input**
* _username_ - full name of the user
* _email_ - email address of the user
* _login_ - required only if the authServer is not set to EMAIL_IS_LOGIN
* _password_ - password chosen by the user
* _password_two_ - password verification
* _token_ - this is a token from a permission share that can be picked up along with the user registration

**output**
* HTML showing the success / error status of the request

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

## Admin functions
All admin functions require the use of an access_token that specifies a user with the admin attribute. If there is no auth_token or the user is not an admin, the return is a JSON object with an _ERROR_ field specifying the error.

### users
Returns a list of all users. The return format is as follows
```javascript
 {"ERROR": false,
  "columns": ["login","name","email","admin","confirmed","date"],
  "data": [ USERDATA ] }
```

### user_details

### impersonate

### reconfirm

## Permission management

### rights

### modrights

### modscope

### claim