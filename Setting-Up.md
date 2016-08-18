TumblrSharp is currently on Nuget as `New TumblrSharp`.  If you want TumblrSharp just for your own use, and don't wish to develop it further, simply use Nuget.

```ps
Install-Package NewTumblrSharp
```

**Important:** Although TumblrSharp originally supported Windows 8 and RT versions, this new version will only maintain the .net45 version.

If you'd like to use TumblrSharp via its source code to continue development, there are two methods.

The following is for Visual Studio users, but the same steps can be used for Xamarin studio, etc. with little modification.

Method 1: Adding Projects as References
========

This method is preferred, as you can easily change the TumblrSharp source if needed without switching projects / reloading `.dll` files.

1. Clone or download the repository
2. Open the project in which you wish to use TumblrSharp
3. Add the `.csproj` files in the `TumblrSharp.Client` and `TumblrSharp` folders to your solution.
4. Depending on your platform, add the `.csproj` file from `TumblrSharp.Net45`, `TumblrSharp.WP8`, or `TumblrSharp.WinRT`.  If you're not sure what you need, it should be safe to stick with `TumblrSharp.Net45`.
5. Add references to all 3 newly added projects in your main project

Method 2: Compiling and adding DLLs
=====

1. Clone or download the repository 
2. Build all included projects
3. Add references to the `.dll` files in your project

