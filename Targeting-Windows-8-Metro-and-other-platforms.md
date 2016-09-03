Although New TumblrSharp does not have separate projects per each platform like the original, you should be able to use
it in any project.  This new project has moved all of the crypography stuff into the PCL itself using a PCL version
of BouncyCastle.  That means one NuGet package fits almost anything you want to do, from desktop apps to Xamarin projects!