This page describes all options in the server configuration file. The file is called OAuthConfig.pm and is located in the cgi-bin directory. For information on the client configuration check the [Client Configuration](Client-Configuration-File) page.

**session**

* _SESSION_COOKIE_NAME_ - name of the cookie by the authServer
* _SESSION_TIMEOUT_ - timeout of the authServer cookie

**database**

You can use either an sqlite3 or mySQL database. Adjust the connect string accordingly.

* _USER_DB_ - database name (mySQL) or path to the database file (sqlite3)
* _MYSQL_USER_NAME_ - username with access to the mySQL auth database
* _MYSQL_USER_PASSWORD_ - password required for the mySQL auth database
* _DBI_CONNECT_ - Perl DBI connect string to access the database
* _EMAIL_IS_LOGIN_ - use the email address as login and do not require a login at registration

**authServer webpage**

* _APPLICATION_NAME_ - title of the authServer as used in the page header
* _TRUSTED_ - application name of the trusted application for single-app mode
* _APPLICATION_URL_ - url of the trusted application or authServer to return to after registration
* _ALLOW_REGISTER_APPLICATION_ - enable / disable display of the application registration
* _ALLOW_REGISTER_USER_ - enable / disable display of the user registration
* _BASE_URL_ - authServer base url
* _IMAGE_DIR_ - relative directory for images
* _JS_DIR_ - relative directory for javascript
* _CSS_DIR_ - relative directory for stylesheets

**email settings**

* _ADMIN_EMAIL_ - administrator email address
* _SMTP_ - SMPT server address used to send registration emails
* _EMAIL_REG_SUBJECT_ - subject line for registration emails
* _EMAIL_REG_PREFIX_ - prefix for the body in the registration email
* _EMAIL_REG_SUFFIX_ - suffix for the body in the registration email
* _EMAIL_SHARE_UNKNOWN_PREFIX_ - prefix for the body in sharing emails to unknown email addresses
* _EMAIL_SHARE_UNKNOWN_SUFFIX_ - suffix for the body in sharing emails to unknown email addresses
* _EMAIL_SHARE_KNOWN_ - email body for sharing to registered email addresses
* _EMAIL_SHARE_SUBJECT_ - subject line for sharing emails