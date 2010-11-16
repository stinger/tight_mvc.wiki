A module is simply a subdirectory in your <code>application</code> folder. Modules are used to split application logic into small parts and separate every single one of them into individual MVC.

TightMVC supports modules transparently - you don't have to write anything anywhere. Just create a directory into your <code>application</code> folder and copy the base <code>models</code>, <code>views</code>, <code>helpers</code> and <code>controllers</code> folder into it.

A typical example of leveraging modules is a website backend. Backends are often created in a subfolder. To achieve similar behavior TightMVC lets you add controllers, models, helpers and views along with layouts inside the subfolder of the <code>application</code> folder and base your MVC logic in that scope. 

This gives you the flexibility to have a frontend Articles controller that simply loads the articles from the database and a backend Articles controller that lets you manage it.