Insights uses OpenID Connect to automatically authenticate users who have a session at the LMS, so that users won't have to login.  The authentication also passes authorization information about which courses the users be granted access to.

To configure this OpenID Connect like, the simplest place on the LMS side is the django admin site (e.g https://openedxinstance.edu/admin).

You need to 1) create an OAuth2 Client and 2) add it to the list of Trusted Clients:

![](https://raw.githubusercontent.com/jbau/jbau.github.io/master/images/Screen%20Shot%202015-02-06%20at%201.10.28%20PM.png)

![](https://raw.githubusercontent.com/jbau/jbau.github.io/master/images/Screen%20Shot%202015-02-06%20at%201.08.01%20PM.png)

You will want to copy those prefilled values into your insights settings.  Our settings are below.  Note that the insights app uses memcache in production (we use ElastiCache), so you need to set that up

```
---
COMMON_DEPLOYMENT: 'stage'
INSIGHTS_MEMCACHE:
  - 'memcacheserver.com:12345'

INSIGHTS_FEEDBACK_EMAIL: '<YOUR VALUE>'
INSIGHTS_MKTG_BASE: 'https://insights.stage.class.stanford.edu'
INSIGHTS_PRIVACY_POLICY_URL: '<YOUR VALUE>'
INSIGHTS_TERMS_OF_SERVICE_URL: '<YOUR VALUE>'
INSIGHTS_SUPPORT_URL: '<YOUR VALUE>'
INSIGHTS_OAUTH2_SECRET: '<PREFILLED VALUE 2 from LMS>'
INSIGHTS_OAUTH2_URL_ROOT: 'https://stage.class.stanford.edu/oauth2'
INSIGHTS_SECRET_KEY: '<Some long random string>'
INSIGHTS_OAUTH2_KEY: '<PREFILLED VALUE 1 from LMS>'
# This will not work on single instance sandboxes
INSIGHTS_DOC_BASE: 'http://edx-insights.readthedocs.org/'
INSIGHTS_LMS_BASE: 'https://stage.class.stanford.edu'
ANALYTICS_API_ENDPOINT: 'https://data-api.stage.class.stanford.edu/api/v0'
INSIGHTS_DATA_API_AUTH_TOKEN: '<TOKEN VALUE FROM API CONFIGURATION>'
INSIGHTS_PLATFORM_NAME: 'Stanford Online'
INSIGHTS_APPLICATION_NAME: 'Insights'
# should match the timezone of your map reduce pipeline
INSIGHTS_TIME_ZONE: 'UTC'
INSIGHTS_LANGUAGE_CODE: 'en-us'
```