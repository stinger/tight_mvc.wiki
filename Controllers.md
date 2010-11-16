Controllers are the heart of your application, as they determine how HTTP requests should be handled.

## what is a Controller? ##

A Controller is simply a class file that is named in a way that can be associated with a URI.

Consider this URI:

    http://example.com/articles/

In the above example, TightMVC would attempt to find a controller named <code>articlescontroller.php</code> in your <code>/application/controllers</code> folder and load it. If the controller class is missing you'll get a HTTP 404 Not found error.

When a controller's name matches the first segment of a URI, suffixed with the keyword controller, it will be loaded. This is not true in case you are using a module. Refer the modules section for more info.

**Note:** Class names must start with an uppercase letter. In other words, this is valid:

    <?php
    class ArticlesController extends ApplicationController 
    {
      function index()
      {
      }
    }
    ?>
Make sure that your controllers extend the <code>ApplicationController</code> class so that it can inherit all of its functions.