Getting Started With Blazor Bootstrap
=====================================

To get started, you first need to set up your development environment for Blazor applications. Refer to [this documentation](https://docs.microsoft.com/en-us/aspnet/core/blazor/get-started) from Microsoft to learn more.

When you have your standard Blazor application created, there are a few things you need to do to get Blazor Bootstrap up and running.


Add Reference to Blazor Bootstrap
---------------------------------
Blazor Bootstrap is [available on Nuget](https://www.nuget.org/packages/BlazorBootstrap.Components/), so you you can simply add a reference to it in Visual Studio, or [use the dotnet CLI](https://docs.microsoft.com/en-us/nuget/consume-packages/install-use-packages-dotnet-cli) to do the same.


Configure Bootstrap
-------------------
You need to add a a reference to the Bootstrap `CSS` and `JavaScript` resources. The simplest way to do this is to add these to the root page of your application.

In Blazor Server applications, this is by default the `/Pages/_Host.cshtml` file. In Blazor WebAssembly projects, the same file is found at `/wwwroot/index.html`.

In the `<head>` section of this file, add the following reference to a compiled version of the Bootstrap CSS styles.

``` HTML
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.4.1/css/bootstrap.min.css" integrity="sha384-Vkoo8x4CGsO3+Hhxv8T/Q5PaXtkKtu6ug5TOeNV6gBiFeWPGFN9MuhOf23Q9Ifjh" crossorigin="anonymous">

```

If you have your own themed version of Bootstrap, then you add a reference to the CSS you've built instead of the above.

Many of Bootstrap's components require JavaScript in order to work properly, so you need to add the following JavaScript references too. Scripts are typically added as the last elements before the closing `</body>` element.

``` HTML
<script src="https://code.jquery.com/jquery-3.4.1.slim.min.js" integrity="sha384-J6qa4849blE2+poT4WnyKhv5vZF5SrPo0iEjwBvKU7imGFAV0wwj1yYfoRSJoZ+n" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
<script src="https://stackpath.bootstrapcdn.com/bootstrap/4.4.1/js/bootstrap.min.js" integrity="sha384-wfSDF2E50Y2D1uUdj0O3uMBJnjuUD4Ih7YwaYd1iqfktj0Uod8GCExl3Og8ifwB6" crossorigin="anonymous"></script>

```


Blazor Bootstrap Scripts
------------------------
Blazor Bootstrap comes with a JavaScript file that its components use to communicate with the Bootstrap JavaScript implementations. Add the following script after the scripts you added above.

``` HTML
    <script src="_content/BlazorBootstrap.Components/bbs.js"></script>
    
```


