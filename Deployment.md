To deploy the Client = Web-Frontend take 3 simple steps:
* copy index.alternativestartup.html and the App-Folder to the root of your site on a webserver of your choice (pure HTML/JS/CSS) using ftp or whatever means you like
* rename index.alternativestartup.html to index.html
* set http://onyourway.at or http://onyourway.de as host in App/app.config.js
done (no Microsoft specific code or requirements here).

To deploy the DB-Server/Webservice:
* install SQL Server Express Edition 2012 (free) or higher
* copy the complete source to a Web-Application on IIS or another webserver with ASP.NET 4.5 (or use the Deployment-Wizard in Microsoft Visual Studio)
* configure the connection string to the database in Web.config
* and finally set the host setting in App/app.config.js to your server
* After the first connection the database is created automatically (for the moment) you'll have to run a script, wich is contained in [the Collaborators Toolkit](The-Contributors-Toolkit) to create some aditional stored procedures.