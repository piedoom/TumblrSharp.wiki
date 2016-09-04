TumblrSharp provides methods to easily create posts of all kinds.  Generally, you will use a combination of the `CreatePostAsync` method and the static factory `PostData` methods.

TextPost
======

```cs
Client.CreatePostAsync(TUMBLR_BLOG_NAME, PostData.CreateText("my new text post!"));
```