~## Your Project
Start a new or open your web project in Visual Studio.

## Download the NuGet package
Download the Intellitect.Journey package from the NuGet feed in 

You can also download the JumpStart package to get a look at some examples.

## Set up your SPA Landing Page
This is typically Home/Index. This file gets modified to reference the _journey.cshtml layout page. This gives your site the journey look. This layout page is only used once on the first page load. This is the page from which all other calls are made.

### Add a Layout Page
    @{ 
        Layout = "~/Views/Shared/_Journey.cshtml"; 
    }

### Set up Styles
Reference the Journey theme file. This is the file to modify if you want to change the color palette.
I have added Bootstrap because it is my favorite tool for layout out pages.
    @section Styles {
        <link href="~/Content/journey/intellitect.journey.theme.css" rel="stylesheet" />
        <link href="~/Content/bootstrap.css" rel="stylesheet" />
    }

### Define Your Menu
The body of the main page is the menu on the left of the page. It is a number of <li> items. Each <li> should contain a data-home-content-url that specifies the URL of the content to load. The class journey-default is used to determine which page should be loaded as the initial home page.

The <li> should contain an <img> tag with a square white on transparent image for the icon. It should also have a <div> with a class of journey-title containing the name of the menu item.

    <li data-home-content-url="@Url.Content("~/journey/home")"
        class="journey-default">
        <img src="~/Content/img/home.png" />
        <div class="journey-title">Home</div>
    </li>
    <li data-home-content-url="@Url.Content("~/journey/docs")">
            <img src="~/Content/img/doc.png" />
        <div class="journey-title">Documentation</div>
    </li>
