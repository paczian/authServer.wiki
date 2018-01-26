The basic action is defined by the action parameter. The different actions are described below.

## Registration

### register_application
* input

    url - url of the target application

    application - name of the target application

* output

    HTML page including the application secret required for the application to initiate the oAuth protocol

### register_user
* input

    username - full name of the user

    email - email address of the user

    login - required only if the authServer is not set to EMAIL_IS_LOGIN

    password - password chosen by the user

    password_two - password verification

    token - this is a token from a permission share that can be picked up along with the user registration

* output

    HTML showing the success / error status of the request

### verify

## oAuth2 Protocol

### dialog

### token

### data

## Admin functions

### users

### user_details

### impersonate

### reconfirm

## Permission management

### rights

### modrights

### modscope

### claim