# General overview

The website is a WordPress blog, we've added a couple of plugins, each with their own responsibilities:
* **WordPress Chaos Client (wpchaosclient)**: This plugin defines a connection to the CHAOS web service, defines reusable classes and auxiliary functions and handles administrative UI for the dependent plugins.
* **WordPress Chaos Search (wpchaos-search)**: This plugin defines functionality to perform a search in a CHAOS repository. It defines a widget to add a search field (named _CHAOS Search_) and a template to display search results on a particular page.
* **WordPress DKA Object (wpdkaobject)**: This plugin defines anything specific to the danskkulturarv.dk which is not generally applicable in a CHAOS context. I.e. the mapping of metadata from the metadata XML to attributes callable when the view (i.e. templates) are rendered.
* **WordPress Tags (wpdkatags)**: This plugin allow users to enter their own tags to each object.
* **WordPress Collections (wpdkacollections)**: This plugin allow objects to be represented in collections. 

# Setting up the website

1. Initially you have to clone the repository onto your development machine or server.
```git clone --recursive https://github.com/DR-Innovation/Danskkulturarv.dk-v3.git```
1. Clone [git@github.com:CHAOS-Community/CHAOS.Portal.Client-PHP.git](https://github.com/CHAOS-Community/CHAOS.Portal.Client-PHP) to ```Danskkulturarv.dk-v3/wp-content/plugins/wpchaosclient/lib/chaos-client```
. Configure your web server (typically Apache) and database (typically MySQL) as you would for any other WordPress site. If using Apache, rewrite_module should be enabled. Note that the wpdkaprogramlistings plugin requires ghostscript, imagemagick and more installed on your server. See the the readme inside the plugin for details.
l. Go to \<repository path\>/Danskkulturarv.dk-v3 and follow the WordPress installation guide
1. When installed and logged in, enable these plugins in sequence: `WordPress Chaos Client`, `WordPress Chaos Search`, `WordPress DKA`. If some messages pop up, do what they say.
1. Activate the _Dansk Kulturarv_ theme.
6. Create a new page named ex. "CHAOS Search Results" and make sure that it gets a nice slug, such as "find". This page will now automatically show search results for a query. (You might have to do step 8 first if trying to create a page returns an error. Just leave the fields for "Page for search results" and "Page for objects" empty and change them after completing step 6+7).
7. Create a new page named ex. "Default organization" and make sure that it gets a nice slug, such as "indhold". This page will act as a default root for all CHAOS object pages.
8. Navigate to the "Settings > CHAOS" to enter the options applicable:
  * Service Path: `http://api.danskkulturarv.dk/`
  * Client GUID: Generate a UUID (you can use unix command: `uuid`)
  * Access Point GUID: `C4C2B8DA-A980-11E1-814B-02CEA2621172` (for DKA material)
  * E-mail and password for authentication: You should have received these
  * Page for search results: Select the page you created in 6.
  * Results per page: `20`
  * JW Player API key: `9r2/s+Ej3IDVCn6ptHGTb4DQnL7vdqeEkwEWEE5ogw==`
  * Page for objects with an unknown organization: Select the page you created in 7.
9. Navigate to the "Settings > Google Analyticator" to enter the options applicable:
  * Click the "Continue Without Authentication" button.
  * Google Analytics logging is: Enabled
  * Google Analytics UID: UA-26415779-1
  * Track all logged in WordPress users: No
  * Display Ad: No
10. Navigate to the "Appearance > Widgets" section and delete any widgets from the _Sidebar_ widget area.
11. Add a _CHAOS Search_ widget to the _Top_-widget area.
12. Add a _CHAOS Object Multi Attributes_-widget on the _CHAOS Object - Main_ widget area and add markup appropriate when presenting a CHAOS object.

Note: If you are developing on the website debugging is a lot easier if you set the `WP_DEBUG` constant to `true` (line 81 of a standard wp-config.php file).

This should be enough to get the basic DKA WordPress site up-and-running.

# Mapping pages to CHAOS organizations
1. Create a page in the WordPress administration, e.g. "DR"
2. Open Screen Settings in the upper right corner and enable "Custom Fields"
3. In the "Custom Fields" metabox, add a key named "chaos_organization"
4. For this key, the value should correspond to the organization found in the CHAOS object metadata. For our "DR" page it is "DR", but the page name and organization name is not necessarily the same.


> Note that a page can be mapped to several organizations; simply add more custom fields.
> The page will now represent the specified CHAOS organizations, such that instead of the default root chosen for CHAOS object pages, pages for CHAOS objects with organization "DR" will now have the "DR" page as root.
> Additionally, created mappings will be present in the "Advanced search filter", such that it is possible to find CHAOS objects with given organizations.

# Additional plugins
There are several plugins to be installed with Danskkulturarv.dk-v3. All these are to be found in the plugins menu
## Tags (WPDKATags)
* When activating Tags it is possible to change the tag system to active, frozen or hidden. This is done in CHAOS Settings.
* A menu name User tags is shown to manage user tags. It is here possible to change, report, allow or delete each tag.
* User tags can be deactivated for only specific objects. Just click in to your object and click freeze in the user tags side menu for the object.

## Collections (WPDKACollections)
* Collections allow you to collect objects into a collection. When an object is in a collection it will show the other objects from the current collection on the object page.
* A collection is created by searching for an object and then click at the top of the object, where there is a '+', on the search page. A modal is revealed and it is now possible to add the current object to an existing collection or to a new one.
* By creating collections it is also possible for the user to search for collections.

## Programguides (WPDKAprogramlistings)
* Allows you to search for old programguides and design posters/postcards that can be saved as png/pdf.

**API** 
* Can be used for other pdf's on danskkulturarv.dk as well - you just need to tell the url the name of the pdf + if you want to create a postcard or a poster
* danskkulturarv.dk/wp-content/plugins/wpdkaprogramlistings/image-print/?pdf=**x**?type=**y**
  * Where **x** == http://files.danskkulturarv.dk/x.pdf and
  * **y** == postcard or poster
  * e.g. danskkulturarv.dk/wp-content/plugins/wpdkaprogramlistings/image-print/?pdf=A-1956-04-08-P-0471&type=card