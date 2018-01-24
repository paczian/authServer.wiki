Welcome to the authServer wiki!

The authServer is an authentication server that supports authentication via the oAuth2 protocol as well as limited user and permission management. It also has sample scripts to create the consumer side of the authentication.

The authServer can be used in two different modes, multi-app and single-app. In either case, users can register accounts at the authServer which are validated via an email token.

In multi-app mode then authentication is provided for a static or an extensible set of applications. For the latter case there is a user interface to register new applications. When the app needs user credentials, it executes the oAuth2 protocol with the authServer. The user is redirected to the authServer site and logs in. The first time around the user is prompted if the app is allowed to receive their credentials. If they confirm, they are redirected to the app which receives an access token that allows retrieval of user data from the authServer.

In single-app mode the authentication is for a single webapp and the authServer is likely located on the same webserver as the webapp itself. The webapp is configured to be trusted which means a user that logs in does not have to confirm they trust the app (this step is skipped). Otherwise the authServer acts the same as in multi-app mode.

The token also allows for creating, editing and sharing of permissions. Permissions have a type and an item field as well as edit, view and owner fields. They are associated with a scope which in turn is associated with one or more users. This is done to enable easy group sharing.

To get started check out the [Tutorial Page](Tutorial).