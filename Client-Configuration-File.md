The client configuration file (ClientConfig.pm) is located on the application machine along with the client script (client.cgi). The files in this repository are example files that implement the oAuth2 scheme. 

* _BASE_URL_ - base url of the webapp
* _APPLICATION_NAME_ - name of the application as registered at the authServer
* _APPLICATION_URL_ - url the authServer redirects to after authentication is complete, must be the same as the one registered at the authServer
* _APPLICATION_SECRET_ - secret provided by the authServer when the app was registered
* _COOKIE_NAME_ - name of the cookie that the credentials are stored in