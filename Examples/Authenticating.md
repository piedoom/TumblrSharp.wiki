To use TumblrSharp properly, you'll need to authenticate with a user account.  Tumblr does provide some unauthenticated API endpoints in their V1 API, but TumblrSharp doesn't cover those (and will most likely never).

Authenticating without OAuth Flow
==========

Often, apps that consume 3rd party APIs use OAuth.  There are a few ways to setup TumblrSharp with OAuth, but the easiest is to use the [Tumblr Console](https://api.tumblr.com/console). Note - this method is only suitable for your own usage (e.g., if you are making a personal bot or anything specific to your own user account.  Please look below if you're looking to make an app that anyone can use).

Sign into your account, create an application, and then enter your Consumer key and Consumer Secret into the [Console](https://api.tumblr.com/console).  Tumblr will then show four sensitive keys - a `consumer key`, `consumer secret`, `oauth_token` and `oauth_token_secret`.  

Here is an example class -

```cs
using DontPanic.TumblrSharp;
using DontPanic.TumblrSharp.Client;

public static class Tumblr
{
	public static string Blog { get; set; }
	public static TumblrClient Client;
	const string CONSUMER_KEY = "xxx";
	const string CONSUMER_SECRET = "xxx";
	const string OAUTH_TOKEN = "xxx";
	const string OAUTH_TOKEN_SECRET = "xxx";

	static Tumblr()
	{
		// create our client
		Client = new TumblrClientFactory().Create<TumblrClient>(CONSUMER_KEY, CONSUMER_SECRET, new DontPanic.TumblrSharp.OAuth.Token(OAUTH_TOKEN, OAUTH_TOKEN_SECRET));
	}
}
```

With that static class set up, you can call methods easily

```cs
UserInfo userInfo = await Tumblr.Client.GetUserInfoAsync();
```


Authenticating with OAuth Flow
========

Coming soon!
