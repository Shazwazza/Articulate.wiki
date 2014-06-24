#Installation

## Umbraco back office

You can install Articulate as an Umbraco package, either by downloading the package from [our.umbraco.com](http://our.umbraco.org/projects/starter-kits/articulate) and installing a local package, or by finding Articulate in the package repository in the Umbraco back office.

Once installed, Articulate will create all of the required documents and also a sample blog post.

## Manually

To manually install a new Articulate blog, you will first need to install the package so the correct document and data types are installed. After that all you need to do is create an 'Articulate' node type in your Umbraco content tree. Articulate will automatically then create all required child nodes. Then all you need to do is publish these nodes and you will have a new Articulate blog root.

If for some reason the Authors or Archive nodes are not set to "List Views", you will need to manually set this in your document type settings for both "Articulate Authors" and "Articulate Archive" doc types - **both of these need to be list views**

## Nuget 

Coming soon...