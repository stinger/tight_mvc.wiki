Helpers, as the name suggests, help you with tasks. Each helper file is simply a collection of functions in a particular category. There is a predefined ApplicationHelper, that assist in creating links, adding CSS, JavaScript blocks and DOCTYPE declarations into your code.

TightMVC always load at least one Helper - the <code>ApplicationHelper</code>. Once loaded, it becomes globally available in your controller and views.

Helpers are typically stored in your <code>application/helpers</code> directory.

Usually helpers are tied to Controllers and provide Controller-specific functions. When TightMVC initially loads a controller it automatically checks if the corresponding helper exists. Helpers should be named after models, suffixed with the keyword <code>Helper</code>. Helpers should extend <code>ApplicationHelper</code> to make use of the functions defined in it.

A typical Helper declaration looks as the following:

    class ArticlesHelper extends ApplicationHelper
    {
    }

Since helpers are extending each other, there's no need to remember where a specific function is declared. In your views you can call helpers as simple as this:

    $this->helpers->my_helper_function($some_parameter)

You can also call helpers from the inside of a Controller if you have to. In this case you might use the following:

    $this->_template->helpers->my_helper_function($some_parameter)