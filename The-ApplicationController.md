The ApplicationController is the base controller in TightMVC. All custom controllers must extend it.

The ApplicationController have some predefined methods to help you build your application logic:

## $this->set() ##

Helps you set variables for using in a view. For example you might have the following inside your controller action:

    $this->set('message','Hello, world!');

Then in the corresponding view you could call:

    echo $message;

## $this->layout_as() ##

Sometimes you might want your actions to be rendered different depending of the call. For instance you might want to have a different layout for AJAX calls and for the regular HTTP calls. The <code>ApplicationController</code> lets you do this by saying anywhere in your controller:

    $this->layout_as('ajax');

Doing so, you should have the <code>ajax.php</code> file in your <code>application/views/layouts/</code> folder

## this->disable_layout() ##

Prevents displaying the layout and renders the action response only. This might be useful when using AHAH calls. Place the following anywhere in your action:

    $this->disable_layout();

## $this->render() ##

There are cases when you might want to call an action view from another action. For instance if you are creating an Article and on something happens during saving the article data you might want to render the Article creation form from the saving action without redirecting user once again.

    $this->render('articles','add');

This will look for a view called <code>add.php</code> in <code>application/views/articles</code> folder

## method chaining ##

You can chain <code>ApplicationController</code> methods. For instance:

    $this->set('message','Hello World!")->disable_layout();