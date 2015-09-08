# Journey Documentation
Journey is a framework for building Azure like web apps.

## Getting Started with the Jump Start
  1. Create an MVC web project (or open your current project).
  2. Download the Intellitect.Journey NuGet package. 
  3. Download the Intellitect.Jounrey.Jumpstart NuGet package.

The Jumpstart package will give you an example controller and some views so you can check out what Journey can do.
You can find the page by navigating to ~/journey. (Where ~ is your web root)

***
## Overview
Journey is designed to make creating Single Page Applications(SPAs) easier and more like the MVC experience. Journey provides a basic navigation layout that gives the user a left to right navigation experience. This has the advantage of helping the user maintain context while browsing and editing data. 

### Usage Notes
While this left-to-right paradigm has advantages, it is not for every case. You should examine your requirements to determine if this paradigm will fit your needs. Additionally, Journey is not currently responsive and ideally  works in landscape mode on larger screens (desktop and tablets).

## How does it work?
Journey works by intercepting the calls in links and posts and instead of submitting them as a request for a new page submits the via AJAX. The results are then added to the current page via a left-to-right paradigm. This allow you to build pages like you would for a regular MVC site. This means that anchor link tags are just like regular sites. With post backs we need to be able to tell Journey whether it should close the page, present the page again with validation issues or whether to to refresh the page or the entire UI.

### Journey Components
Journey contains several core components that enable integration with your application.
  1. /scripts/intellitect.journey.js is the JavaScript library that enables Journey to work. This is added to the project automatically via the _journey.cshtml master page.
  2. /content/journey/intellitect.journey.css is the base css style file for the layout of Journey
  3. /content/journey/intellitect.journey.theme.css is the css style file that contains information about colors and things that an end user would typically want to modify. 
  4. /IntelliTect.Journey.cs is a helper file that provides an easy way to tell the framework on the client that you want to close or refresh a page. 
  5. /Views/Shared/_journey.cshtml is the Journey master page. Since Journey is a SPA, this should be the master page for what is typically the /home/index.cshtml file. 
  6. /Views/Shared/_JourneyHome.cshtml is the master page for any home pages you want to display. This doesn't have to be used, but it provides a consistent look and feel.
  7. /Views/Shared/_JourneyPage.cshtml is the master page for any additional pages you want to display. Again, this doesn't have to be used, but it provides a consistent look and feel.

There are three primary places where you will insert your code into Journey. 
  1. The /Home/Index page is where you will set up your navigation menu along the left side of the application. The menu items on the left can either open a home page or open a pop up. The Jumpstart package will show how to do this. 
  2. Home pages appear directly to the right of the menu bar. There will always be one home page displayed at all times. Home pages have links that open regular Journey pages.
  3. Journey pages are opened from home pages and provide the left to right navigation feel.




