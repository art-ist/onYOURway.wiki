# Code Dependencies
There are four extends to wich you can use or extend the **onYOURway** at the moment.
* Basic mapping functionality
* Extended map features
* The entire **onYOURway** web app
* ... and there is the service layer
To give you an overview about the software dependencies and the required skills to develop for **onYOURway** I'll list the main dependencies for the above scopes. You'll find much of these in the about page (Impressum) on [onYOURway.at](onYOURway.at) as well. But actually and of course the only source of truth s the code;-) So to be shure to get really everything and for reference of the version of each used library, have a look at the repo. (A breef overview on its structure can be found at [How-the source is organized](How the source is organized))

## The client (frontend)

### Basic mapping functionality 
**(JavaScript/HTML/CSS)**
* [RequireJS](http://requirejs.org/) - JavaScript file and module loader
* [jQuery](http://jquery.com/) - HTML document traversal and manipulation made simpler
* [Leaflet](http://leafletjs.com/) - JavaScript Library for Mobile-Friendly Interactive Maps (+extensions)
* [Knockout](http://knockoutjs.com/) - Declarative databinding between the HTML and a JavaScript ViewModel
* [Breeze](http://www.breezejs.com/) - Query data from server, local change tracking
* [Bootstrap](http://getbootstrap.com/) - The CSS of **onYOURway** is based on Bootstrap 3

### Extended map features 
**(JavaScript/HTML/CSS)**
* (all basic mapping dependencies)
* [jsts]() - Geometry calculations used for **onYOURways** unique near-distance-indicator
* [jQueryUI](http://jqueryui.com) - Some form controls like the time slider are based on jQueryUI
* [Moment.js](http://momentjs.com/) - Parsing, validating, manipulating, and formatting dates
* [opening_hours.js](https://github.com/ypid/opening_hours.js) - Parse (OSM compliant opening_hours)[http://wiki.openstreetmap.org/wiki/Key:opening_hours]

### The entire **onYOURway** web app 
**(still pure JavaScript/HTML/CSS)**
* (all extended map feature dependencies)
* [Durandal](http://durandaljs.com/) - Single Page Application (SPA) framework supporting the MVVM pattern

## The server

### The service layer 
**(TSQL/C#)**
The service layer is built on 
* [Entity Framework 6](https://entityframework.codeplex.com/) - object-relational mapper
* [ASP.NET Web API 2](http://www.asp.net/vnext/overview/aspnet-web-api) - JSON Web API framework
* [Breeze](http://www.breezejs.com/) - Breeze server component extending Web API for breeze.js

We are currently testing to run the service layer using [Mono](http://www.mono-project.com/) for platform independency.

### The database layer
* [Microsoft SQL Server](http://www.microsoft.com/en-us/server-cloud/products/sql-server-editions/default.aspx) 2008 Express Edition (or higher) - SQL Database with XML and geography capabilities

We plan to add support for at least one alternative database system. Propably PrstgreSQL+PostGIS or MySQL/MariaDB. If you want this: Your help would be apreciated.

Except of the SQL Server database the server components, even though some are provided by Microsoft, are open source (see [Github repos for Microsoft components](https://github.com/Microsoft/dotnet)) as well as all client library dependencies. And the service API is a pure JSON based API so the service layer could be easily replaced by a different implementation.