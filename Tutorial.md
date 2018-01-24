This document will walk you through the steps to get the authServer connected to your application. For more detailed information on all options take a look at the [Server Configuration](Server-Configuration-File) and the [Client Configuration](Client-Configuration-File).

### Webserver setup

The authServer is written in perl and requires the webserver that hosts it to support perl-cgi execution. All perl modules must be deployed into the cgi-bin directory. All stlyesheet, javascript and image resources must go into the relative directories to the html base as specified in the OAuthConfig.pm. This repository includes an httpd.conf example for an apache webserver.

### Database setup

The first thing you should choose is which database system you want to use. There are database setup files for both mySQL (dbsetup.mysql) and sqlite3 (dbsetup.sqlite).

