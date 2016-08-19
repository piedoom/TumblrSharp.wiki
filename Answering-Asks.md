> If you'd like a more in-depth view on how `AnswerPost`s are actually handled with the Tumblr API, take a look at my post [here](https://vaporsoft.net/publishing-asks-with-your-tumblr-bot-2/).  (It's in Ruby, but you should be able to get the gist of it)

Currently, the Tumblr API functions like this:

1. Get a list of submissions
2. Find the submission ID and edit the post
3. Make any changes, and change the `state` to `published`

It's a little confusing - some might expect an endpoint specifically for answering an Ask - however, Tumblr treats `Answer` posts as though they are just post drafts.  To my knowledge, this isn't documented very well anywhere.

Example
======

Let's assume we've already [Authenticated](Authenticating), and have a Tumblr `Client`.

```cs
// first, we get a list of all posts
BasePost[] inbox = Client.GetSubmissionPostsAsync(TUMBLR_BLOG_NAME);

// loop through our inbox
foreach (var message in inbox)
{
  // cast our generic BasePost to an AnswerPost to expose relevant information
  AnswerPost ask = (AnswerPost)message;
  
  // edit our post and publish
  Client.EditPostAsync(
      TUMBLR_BLOG_NAME, 
      ask.Id, PostData.CreateAnswer(
              answer: "my response", 
              tags: new string[0], 
              state: PostCreationStatePublished));
}
```

It's worth noting that the above implements two fixes to the original `TumblrSharp` package.  The new static method `CreateAnswer` is necessary for building a correct edit.  Additionally, New TumblrSharp will ALWAYS send the post `state`, whereas older versions would suppress states of `published`, making it impossible to publish asks.
