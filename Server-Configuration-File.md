This page describes all options in the server configuration file. The file is called OAuthConfig.pm and is located in the cgi-bin directory. For information on the client configuration check the [Client Configuration](Client-Configuration-File) page.

**Session**

SESSION_COOKIE_NAME - name of the cookie by the authServer
SESSION_TIMEOUT - timeout of the authServer cookie

**Database**

You can use either an sqlite3 or mySQL database. Adjust the connect string accordingly.
USER_DB - database name (mySQL) or path to the database file (sqlite3)
MYSQL_USER_NAME - username with access to the mySQL auth database
MYSQL_USER_PASSWORD - password required for the mySQL auth database
DBI_CONNECT - Perl DBI connect string to access the database

# Name of the authServer. If you use the authServer for a single application, you can use
# the name of that application and its URL here. In this case you should also set TRUSTED
# to the same value.
# The TRUSTED application does not require the user to confirm they want to share their
# information with the app. Set this to 0 if you do not want to use any trusted application.
use constant APPLICATION_NAME => "Authentication Server";
use constant TRUSTED => "Demo App";
use constant APPLICATION_URL => "http://localhost/index.html";

# Setting this to true will enable the registration of applications / users (if oAuth.cgi is
# called without any parameters)
use constant ALLOW_REGISTER_APPLICATION => 0;
use constant ALLOW_REGISTER_USER => 1;

# base and relative urls for the authServer and its images, javascript and stylesheets
use constant BASE_URL => 'http://localhost';
use constant IMAGE_DIR => '/images/';
use constant JS_DIR => '/js/';
use constant CSS_DIR => '/css/';

# response email and SMTP server used in registration and sharing emails
use constant ADMIN_EMAIL => "mg-rast\@rt.mcs.anl.gov";
use constant SMTP => "smtp.mcs.anl.gov";
use constant EMAIL_IS_LOGIN => "";
use constant EMAIL_REG_SUBJECT => "";
use constant EMAIL_REG_PREFIX => "";
use constant EMAIL_REG_SUFFIX => "";
use constant EMAIL_SHARE_UNKNOWN_SUFFIX => "";
use constant EMAIL_SHARE_SUBJECT => "";
use constant EMAIL_SHARE_UNKNOWN_PREFIX => "";
use constant EMAIL_SHARE_KNOWN => "";
use constant EMAIL_SHARE_SUBJECT => "";