## Sitemap Examples from "Best Practices, Tips & Tricks" Webinar Series
[Watch Webinar](https://mcp.hubs.vidyard.com/watch/rNQnpmz7JLe8LfYehxim9x)
***

### Promises for Page Matches
You can utilize javascript [Promises](https://www.w3schools.com/js/js_promise.asp) directly within pageType isMatch functions to verify that a that a condition has been met before attempting to capture any details from the web page. This example highlights waiting for a specific element to load on the web page before trying to confirm a page type match.
<br>
[link to code >>](https://github.com/christopher-longSFDC/mcp/blob/main/sitemap/isMatchPromise/sitemap_example_promise.js)<br>
<br>
***

### Cookie Domains & Allowed Domains
For circumstances where you have the same Sitemap running on more than one website and those websites have completely different domains, you must set the _cookie domain_ accordingly. This example highlights how to set the cookie domain and also how to define and check allowed domains for an added level of assurance that the Sitemap can only be initialized on pre-defined websites.
<br>
[link to code >>](https://github.com/christopher-longSFDC/mcp/blob/main/sitemap/cookieDomainsAllowedDomains/sitemap_example_cookie_allowed_domains.js)<br>
<br>
***

### Global Locale
This example highlights how to set the locale in the Global object.
<br>
[link to code >>](https://github.com/christopher-longSFDC/mcp/blob/main/sitemap/globalLocale/sitemap_example_global_locale.js)<br>
<br>
***

### Retrieve Querystring Parameter
This example highlights how to retrieve the value of a querystring parameter and then set a user attribute to that same value.
<br>
[link to code >>](https://github.com/christopher-longSFDC/mcp/blob/main/sitemap/querystringParameter/sitemap_example_querystring_parameter.js)<br>
<br>
***

### Browser Geolocation
While the beacon script for MC Personalization will capture the geolocation of a user, that location is not made available to the Sitemap.
This example highlights how to get the geolocation from the browser for use in the Sitemap and then check the distance between it and a different location.
<br>
[link to code >>](https://github.com/christopher-longSFDC/mcp/blob/main/sitemap/browserGeoLocation/sitemap_example_browser_geolocation.js)<br>
<br>
***

### Custom Purchase Attributes
This example highlights how to set custom attributes on the line item of a purchase. This information cannot be used in segmentation but it can be used in campaign templates. This has only been verified to work with the SalesforceInteractions namespace.
<br>
[link to code >>](https://github.com/christopher-longSFDC/mcp/blob/main/sitemap/customPurchaseAttributes/sitemap_example_custom_purchase_attributes.js)<br>
<br>
***

### Element Position in Viewport
This example highlights three things:
* How to track when a specific HTML element is within the [browser viewport](https://www.w3schools.com/css/css_rwd_viewport.asp)
* Dispatch a custom event
* Use `SalesforceInteractions.listner` to listen for the custom event

<br>
[link to code >>](https://github.com/christopher-longSFDC/mcp/blob/main/sitemap/viewportPosition/sitemap_example_viewport_position.js)<br>
<br>
***