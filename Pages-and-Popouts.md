### Pages and Popouts

Journey supports several different types of display objects.

## Page Concepts
Pages in Journey are loaded dynamically and appended into your page. Once they are added, they are displayed so the user can see them. They have an animation that causes them to slide out from left to right. Nothing special needs to be done for pages that do not have content that requires JavaScript. Pages with JavaScript must register the scripts they need to run.

Page Structure


## Page Scripts
There are three types of page scripts: Load, Unload, and Refresh.

#Load Script
The Load script is used when you would typically use a jQuery ready method. Because the page never reloads from scratch, the jQuery ready method doesn't fire correctly when it is loaded via AJAX. It can fire before all the items on the page are ready resulting in missed jQuery bindings. 
The Load script should include any event binding or data binding that the form needs. If you are using a tool like Knockout, be sure to not bind to the entire page but only the main element on the page.

#Home Pages. 