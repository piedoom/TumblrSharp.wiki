Directly from the [original developer](https://tumblrsharp.codeplex.com/),

>Since PCLs have limited access to the .NET framework API (basically the intersection of all the selected platforms) I had to abstract out the cryptographic classes required to sign the OAuth requests as an interface and take that interface as a dependency. When creating instances of the OAuthClient or TumblrClient classes you will have to pass a concrete implementation of this dependency - or simply use one of the provided platform-specific extensions:

In other words, in the case TumblrSharp does not support your target platform, you will need to re-implement a few classes found in the `.Net45` package, they are - 

`HmacSha1HashProvider.cs`

`OAuthClientFactory`

and

`TumblrClientFactory`.

I have not yet tested this library on UWP, although I would assume it works fine.  If not, please open an issue and it will be added.

It is worth noting that the original TumblrSharp also supported WindowsRT and Windows 8, however this new repository only supports Net45 at the moment, as RT and Win8 are outdated.  However, in the edge case that you need either of these, you can download the original TumblrSharp binaries and add a reference to the respective DLL.  Tumblr Auth has not changed in *years*, so it is unlikely that a breaking change will be introduced for some time.