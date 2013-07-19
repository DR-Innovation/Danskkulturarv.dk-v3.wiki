# General overview

The website is a WordPress blog, we've added a couple of plugins, each with their own responsibilities:
* **WordPress Chaos Client (wpchaosclient)**: This plugin defines a connection to the CHAOS web service, defines reusable classes and auxiliary functions and handles administrative UI for the dependent plugins.
* **WordPress Chaos Search (wpchaos-search)**: This plugin defines functionality to perform a search in a CHAOS repository. It defines a widget to add a search field (named _CHAOS Search_) and a shortcode (named _chaosresults_) to display search results on a particular page.
* **WordPress DKA Object (wpdkaobject)**: This plugin defines anything specific to the danskkulturarv.dk which is not generally applicable in a CHAOS context. I.e. the mapping of metadata from the metadata XML to attributes callable when the view (i.e. templates) are rendered.

# Setting up the website

1. Initially you have to clone the repository onto your development machine or server.
2. Configure your web server (typically Apache) and database (typically MySQL) as you would for any other WordPress site.
3. Now enable these plugins in sequence: _WordPress Chaos Client, WordPress Chaos Search, WordPress DKA Object_.
4. Activate the _Dansk Kulturarv_ theme.
5. Create a new page named ex. "CHAOS Search Results" and make sure that the slug is "search" for the .htaccess rewrite rules to work (if WordPress is not updating the slug - try in QuickEdit mode on the pages overview table). Insert the `[chaosresults]` shortcode as the only content on this page.
6. Navigate to the "Settings > CHAOS" to enter the options applicable:
  * Service Path: http://api.chaos-systems.com/
  * Client GUID: Generate a UUID (ex: 49e6c39f-35cc-4a22-b483-e2a7466b214d)
  * Access Point GUID: C4C2B8DA-A980-11E1-814B-02CEA2621172 (for DKA material)
  * Page for search results: Select the page you created in 5.
7. Navigate to the "Appearance > Widgets" section and delete any widgets from the _Sidebar_ widget area.
8. Add a _CHAOS Search_ widget to the _Top_-widget area.
9. Add a _CHAOS Object Multi Attributes_-widget on the _CHAOS Object - Main_ widget area and add markup appropriate when presenting a CHAOS object.
10. Create a new page named ex. "Frontpage" and populate it with content for the frontpage, select this in under "Settings > Reading > Front page displays > A static page"

This should be enough to get the basic DKA WordPress site up-and-running.