TightMVC has a default ApplicationHelper with some usefult methods in it.

## $helpers->doctype() ##

You might want to define a DOCTYPE for your layouts. By default TightMVC is heading to HTML5, since it's the most advanced version out there. However if you like to use XHTML 1.1 you can write:

    $helpers->doctype('XHTML11');

For HTML5 you can either write:

    $helpers->doctype();

or 

    $helpers->doctype('HTML5');

Below is the list of the supported DOCTYPEs:

-  HTML5
-  XHTML11
-  XHTML1_STRICT
-  XHTML1_TRANSITIONAL
-  XHTML1_FRAMESET
-  XHTML1_BASIC
-  HTML4_STRICT
-  HTML4_TRANSITIONAL
-  HTML4_FRAMESET
-  HTML32
-  HTML20

## $helpers->sanitize() ##

This helper does a simple sanitize on the input string. It strips all the HTML tags and slashes to prevent SQL injection or session hijack attempts.

You can use it like this:

    $data = '<script type="text/javascript">alert("Boo");</script>';
    $data = $helpers->sanitize($data);
    var_dump($data)
    // will produce: string(13) "alert("Boo");" 

## $helpers->slug() ##

This helper produce a nice formatted string that can be included in your URIs for better SEO visibility. You could use it as follows:

    $title = 'How TightMVC handles it?';
    $seo_title = $helpers->slug($title);
    // will produce: string(23) "how-tightmvc-handles-it"


## $helpers->include_css() ##

To include local CSS files you should call this helper. CSS files should be placed in your <code>public/css/</code> directory. By default there is one css file in this directory - the <code>application.css</code>. To include it in your layouts you might call:

    $helpers->include_css('application');

## $helpers->include_js() ##

To include local JavaScript files you should call this helper. JavaScript files should be placed in your <code>public/js/</code> directory. By default there is one JavaScript file in this directory - the <code>application.js</code>. To include it in your layouts you might call:

    $helpers->include_js('application');

## $helpers->link() ##

As you have probably guessed this helper is used to create internal links. It handles modules automatically so you don't have to write them. To make a link to a specific action do the following:

    $helper->link('A test link','articles/view/1','article');

For the default module this will produce the following link:

    <a href="articles/view/1" class="article">A test link</a>

If you are calling the link helper from a view in a different module, for example - the "admin" module, this will produce the following link:

    <a href="admin/articles/view/1" class="article">A test link</a>