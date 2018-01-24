This document will walk you through the steps to get the authServer connected to your application. For more detailed information on all options take a look at the [Server Configuration](Server-Configuration-File) and the [Client Configuration](Client-Configuration-File).

### Webserver setup

The authServer is written in perl and requires the webserver that hosts it to support perl-cgi execution. All perl modules must be deployed into the cgi-bin directory. All stlyesheet, javascript and image resources must go into the relative directories to the html base as specified in the OAuthConfig.pm. This repository includes an httpd.conf example for an apache webserver.

### Database setup

The first thing you should choose is which database system you want to use. There are database setup files for both mySQL (dbsetup.mysql) and sqlite3 (dbsetup.sqlite).

### Server Configuration File

Edit the server configuration file OAuthConfig.pm and set the following minimal parameters:

* _ALLOW_REGISTER_APPLICATION_ should be set to 1 initially, at least until you have registered your application.
* _ADMIN_EMAIL_ should be send to the sender address you want the users to receive their registration emails from 
* _SMTP_ must be a valid SMTP server address your webserver is allowed to use
* _EMAIL_REG_SUBJECT_ needs to be set to create valid registration emails

You should now see the authServer user interface in your browser at

http://localhost/authServer/oAuth.cgi

### Client Setup

Your web-app needs to be set up to talk to the authServer. The first thing you need to do is register you app at the authServer. In the browser in the **Register Application** section you need to register your application at the authServer. The _APPLICATION_NAME_ and _APPLICATION_URL_ you enter here need to be the same you put into the client configuration file ClientConfig.pm. Once your app is registered you will receive an application secret. This values needs to go into the _APPLICATION_SECRET_ variable in the config file.
