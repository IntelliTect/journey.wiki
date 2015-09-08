## Your Project
Start a new or open your web project in Visual Studio.

## Download the NuGet package
Download the Intellitect.Journey package from the NuGet feed in 

You can also download the JumpStart package to get a look at some examples.

## Set up your SPA Landing Page
This is typically Home/Index. This file gets modified to reference the _journey.cshtml layout page. This gives your site the journey look. This layout page is only used once on the first page load. This is the page from which all other calls are made.

### Add a Layout Page
`@{ Layout = "~/Views/Shared/_Journey.cshtml"; }`

### Set up Styles
`@section Styles {
<link href="~/Content/journey/intellitect.journey.theme.css" rel="stylesheet" />
<link href="~/Content/bootstrap.css" rel="stylesheet" />
}`
