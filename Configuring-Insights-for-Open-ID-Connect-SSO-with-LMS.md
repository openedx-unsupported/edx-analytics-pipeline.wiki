Insights uses OpenID Connect to automatically authenticate users who have a session at the LMS, so that users won't have to login.  The authentication also passes authorization information about which courses the users be granted access to.

To configure this OpenID Connect like, the simplest place on the LMS side is the django admin site (e.g https://openedxinstance.edu/admin).

You need to 1) create an OAuth2 Client and 2) add it to the list of Trusted Clients:

![](https://raw.githubusercontent.com/jbau/jbau.github.io/master/images/Screen%20Shot%202015-02-06%20at%201.10.28%20PM.png)

![](https://raw.githubusercontent.com/jbau/jbau.github.io/master/images/Screen%20Shot%202015-02-06%20at%201.08.01%20PM.png)