Models are optionally available for those who want to use a more traditional MVC approach.

## What is a Model? ##

Models are PHP classes that are designed to work with information in your database. For example, let's say you use TightMVC to manage a collection of articles. You might have a model class that contains functions to insert, update, and retrieve your articles' data. Here is an example of what such a model class might look like:

    class Article extends ApplicationModel 
    {
    
      function get_latest_articles()
      {
        return $this->order_by('created_at','DESC')->limit(10)
        ->page(0)->find();
      }

      function store($article_id=NULL)
      {
        if($article_id !== NULL)
        {
          $this->id = $article_id
        }
        $this->title   = $_POST['title']; // read the below note
        $this->content = $_POST['content'];
        $this->date    = time();
        $this->save();
      }
    }

> **Note:** In this example we're using $_POST directly. This is a bad practice, and a more common approach would be to use the PHP's [filter_var](http://php.net/manual/en/function.filter-var.php) function

Model classes are stored in your <code>application/models/</code> folder.