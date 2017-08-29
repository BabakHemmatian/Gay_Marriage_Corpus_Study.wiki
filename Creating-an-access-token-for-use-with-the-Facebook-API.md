To use [Facebook's Graph API](https://developers.facebook.com/docs/graph-api/), you will first need to log in to Facebook and register an application at https://developers.facebook.com.

# Creating a short-term access token
You can play around with the Graph API at https://developers.facebook.com/tools/explorer. Here, you will also be able to create a short-term access token. This token will expire in an hour or two.

Before generating your token, make sure "Application" is set to the name of your application. You can toggle this in the drop-down menu at the top right corner of the page; it defaults to Graph API Explorer. This project only queries publicly available data, so using a short-term token generated for the Graph API is fine, but cannot be converted into a long-term access token (see below).

Select "Get user access token", and your short-term token should appear in the "Access Token" field at the top of the Explorer's GUI.

When your short-term token expires, you can refresh it this way as many times as needed.

# Creating a long-term access token

Your short-term access token can be converted into a long-term access token. If you've configured everything properly, the following HTTPS GET request will return a long-term access token that will be good for about 60 days:

```
$ curl -X GET "https://graph.facebook.com/oauth/access_token?grant_type=fb_exchange_token&client_id={CLIENT_ID}&client_secret={CLIENT_SECRET}&fb_exchange_token={SHORT_TERM_ACCESS_TOKEN}"
```
In our case, CLIENT_ID and CLIENT_SECRET refer to your app's ID and Secret, respectively. These can both be found on the Dashboard page of your application (which can be found be logging on and clicking on your application [here](https://developers.facebook.com/apps/)). SHORT_TERM_ACCESS_TOKEN refers to the short-term token you generated as per the steps above.

Once generated, store your access token in a safe file that is readable by this library. In `utils.py`, set the ACCESS_TOKEN_FILE variable equal to the path of this file.

More details on creating and managing access tokens can be found in [Facebook's API docs](https://developers.facebook.com/docs/facebook-login/access-tokens/).
