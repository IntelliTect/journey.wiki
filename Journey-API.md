### The Journey API
The Journey API provides programmatic access to the under laying features of the framework.

# Instantiating
The primary JavaScript object of the framework is `journey`. This object is instantiated when you load the intellitect.journey.js JavaScript file.

## The API
The API has several classes and several methods to manage the pages within the Journey Framework. Most of these are used internally. Below are the methods that would be of use to developers wishing to get a bit more from the Journey.

# App, Pages, Setup and Configuration
`journey.refresh()`: Refreshes the entire app.

`journey.refreshPage(pageId)`: Refreshes the specified page based on the data-journey-script tag.

`journey.closeCurrentPage()`: Closes the current page, the one farthest to the right.

`journey.popoutSetup(popupId, callback)`: Adds a callback for when the user clicks on a popup or popover menu item.

`journey.showPopout(data-content-id)`: Opens a popout menu. the data-content-id is the attribute used on the popout menu entry on the index page. The JavaScript below open the li element.

    <li data-content-id="notifications-content">
        <img src="~/Content/img/notification.png" />
        <div class="journey-title">Notifications</div>
    </li>

    journey.showPopout('notifications-content');

`journey.register(pageId, registrationCallbackObject)`: Adds a callback for when the page opens, closes, and refreshes. The object should have the following form:

    {
        load: function() {},
        refresh: function() {},
        unload: function() {},
    }


# Utilities
`journey.showBusy`: Shows a busy indicator to the right of the rightmost page.

`journey.hideBusy`: Hides the above busy indicator

`journey.showBusyOverlay`: Shows a busy indicator that overlays the entire screen and doesn't allow for user input. This sets a timer that provides the user with a way to refresh the page after `journey.busyOverlayFailureTimeoutInSeconds` seconds. If this time passes, the user will be prompted to refresh now or wait. After `journey.busyOverlayFailurePromptTimeoutInSeconds` seconds the page will automatically refresh.

`journey.hideBusyOverlay`: Hides the above overlay.

`journey.connectionBad`: Call this method to let the framework know that the network connection is not working. It will display an indicator in the upper left that the network connection has been lost. This is handy to use when AJAX calls fail. 

`journey.connectionGood`: Call this to undo the above setting. Typically used on a successful AJAX call.

`journey.setHeights`: Adjusts heights of pages to fit in the SPA. Use this only if you modify the page sizing manually. This should be done automatically in most cases.

`journey.updateAddressBar`: If set to true (default) the address bar with update with a URL that represents the current journey. This can be entered into a browser's address bar to load the same journey.




 
