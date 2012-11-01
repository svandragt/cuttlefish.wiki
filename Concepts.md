__Posts__ are listed in the index page. Pages contain a section of YAML followed by Markdown, by default.<br>
__Pages__ just contain markdown content, by default. In the _basic_ theme, pages are linked from the footer. <br>
__Configuration__ settings override the defaults.<br>
Manage your __data models and theming logic__ using the MVC classes in the _public/application_ folder.<br>


## Request object:

-	Cache
-	Log
-	Environment
-	Security
-	Controller
	-	Records
	-	Model
	-	View


## Controllers:

-	Home (posts) default homepage
-	Admin (no model) administration section
-	Archive (posts) post archive
-	Errors (page) custom error pages
-	Feeds (posts) feed of posts
-	Images (file) content images
-	Pages (page) individual pages
-	Posts (post) individual posts


## Model types:

-	File (present bare file)
-	Page (structure for pages)
-	Post (structure for posts)


## View types:

-	Html (templated content)
-	Feed (xml representation)
-	File (download)
