Layouts are kind of wrappers for providing a consistent look of your views. There is one base layout, the <code>application.php</code> defined in the <code>applications/views/layouts/</code> folder. If you define a layout, named after an existing controller (without the 
"controller" suffix) it will be loaded by default when rendering this controller's actions.

Consider that you have an ArticlesController. If you place a file calles <code>articles.php</code> in your <code>application/views/layouts/</code> it will be loaded by default. If such file does not exist the <code>application.php</code> will be used instead.

Here's the main <code>application.php</code> layout

    <?php echo $this->content; ?>

An imaginary HTML5-enabled application layout could look like this:

    <?php echo $helpers->doctype(); ?>
    <html>
      <head>
        <meta charset="utf-8" />
        <title>TightMVC</title>
        <?php echo $helpers->include_css('application'); ?>
        <!--[if lt IE 9]>
          <script
          src="http://html5shim.googlecode.com/svn/trunk/html5.js">
          </script>
        <![endif]-->
        <?php echo $helpers->include_js('application'); ?>
      </head>
      <body>
        <?php echo $this->content; ?>
      </body>
    </html>