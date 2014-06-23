The easiest way to create a theme is to choose an existing theme with the feature set that you require and copy/paste it's folder. Then to name your theme, just name the copied folder with the theme name of your choice.

## Working with models

All of Articulate theme parts are strongly typed. The underlying model that controls all of the main views is:

`Articulate.Models.IMasterModel`

which inherits from `IPublishedContent` so you still get all of those features as well.

There are quite a few Articulate helper methods that rely on `Articulate.Models.IMasterModel` so it's very easy to just pass the current model for pages into these helper methods.

Here are the models for each main view, each of which implements `Articulate.Models.IMasterModel` and also inherits from `IPublishedContent`

* Post.cshtml = `Articulate.Models.PostModel`
* List.cshtml = `Articulate.Models.ListModel`
* Tags.cshtml = `Articulate.Models.TagListModel`

### IMasterModel

These are the properties of IMasterModel:

    string Theme { get; }
    IPublishedContent RootBlogNode { get; }
    IPublishedContent BlogArchiveNode { get; }
    string Name { get; }
    string BlogTitle { get; }
    string BlogDescription { get; }
    string BlogLogo { get; }
    string BlogBanner { get; }
    int PageSize { get; }
    string DisqusShortName { get; }
    string CustomRssFeed { get; }

### PostModel

These are the properties of PostModel:

	IEnumerable<string> Tags {get;}
	IEnumerable<string> Categories {get;}
	bool EnableComments {get;}
	AuthorModel Author {get;}
	string Excerpt {get;}
	DateTime PublishedDate {get;}
	IHtmlString Body {get;}

### ListModel

These are the properties of ListModel:

	PagerModel Pages {get;}

### TagListModel

These are the properties of ListModel:

	PostTagCollection Tags {get;}