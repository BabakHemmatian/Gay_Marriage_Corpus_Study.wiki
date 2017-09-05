To use [Facebook's Graph API](https://developers.facebook.com/docs/graph-api/), you will first need to log in to Facebook and register an application at https://developers.facebook.com.

# Getting your app ID and secret
Both your app's ID and secret can be found on the Dashboard page of your application (which can be found be logging on and clicking on your application [here](https://developers.facebook.com/apps/)).

If the library needs your app ID or secret, it will look in `APP_ID_FILE` or `APP_SECRET_FILE` respectively. These file paths can be configured in `config.py`. If specified, they should contain your keys in plain text. If the library can't find these files, it will prompt you to enter your ID/secret as needed.

# Creating a short-term access token
You can play around with the Graph API at https://developers.facebook.com/tools/explorer. Here, you will also be able to create a short-term access token. This token will expire in an hour or two.

Before generating your token, make sure "Application" is set to the name of your application. You can toggle this in the drop-down menu at the top right corner of the page (it defaults to Graph API Explorer). This project only queries publicly available data, so using a short-term token generated for the Graph API is fine, but cannot be converted into a long-term access token (see below).

Select "Get user access token", and your short-term token should appear in the "Access Token" field at the top of the Explorer's GUI.

When your short-term token expires, you can refresh it this way as many times as needed.

# Creating a long-term access token

Your short-term access token can be converted into a long-term access token. The following function call will return a long-term access token that will be good for about 60 days:

```
> from utils import *
> create_long_term_token()
```

If the library needs your access token, it will look in `ACCESS_TOKEN_FILE` (configured in `config.py`). If it can't find these files, it will prompt you to enter the token as needed. Since it needs the access token for every query it makes to the API, it might make your life easier to save the token to file.

More details on creating and managing access tokens can be found in [Facebook's API docs](https://developers.facebook.com/docs/facebook-login/access-tokens/).