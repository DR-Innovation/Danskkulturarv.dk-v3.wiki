# Setting up the website

The website is a wordpress blog, we've added a couple of plugins, each with their own responsibilities:
* **wpchaosclient**: This plugin defines a connection to the CHAOS web service, defines reusable classes and auxiliary functions and handles administrative UI for the dependent plugins.
* **wpchaos-search**: This plugin defines functionality to perform a search in a CHAOS repository. It defines a widget to add a search field (named _CHAOS Search_) and a shortcode (named _chaosresults_) to display search results on a particular page.
* **wpdkaobject**: This plugin defines anything specific to the danskkulturarv.dk which is not generally applicable in a CHAOS context. I.e. the mapping of metadata from the metadata XML to attributes callable when the view (i.e. templates) are rendered.