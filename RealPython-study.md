Web

### Discover Flask, Part 1 – Setting Up a Static Site
[https://realpython.com/introduction-to-flask-part-1-setting-up-a-static-site/](https://realpython.com/introduction-to-flask-part-1-setting-up-a-static-site/)

### Python REST APIs With Flask, Connexion, and SQLAlchemy
[https://realpython.com/flask-connexion-rest-api/](https://realpython.com/flask-connexion-rest-api/)

First, you’ll create a simple web server using the **Flask** Micro Framework.

`> # Create the application instance`  
`> app = Flask(__name__, template_folder="templates")`


Now let’s add a REST API endpoint. To do this, you’ll use the **Connexion** module. The Connexion module allows a Python program to use the Swagger specification.

`> # Create the application instance`  
`> app = connexion.App(__name__, specification_dir='./')`

`> # Read the swagger.yml file to configure the endpoints`  
`> app.add_api('swagger.yml')`

Here's the source code:
[https://github.com/realpython/materials/tree/master/flask-connexion-rest](https://github.com/realpython/materials/tree/master/flask-connexion-rest)

version_1: This version contains the initial web server that serves up the home.html file.  
version_2: This version contains the web server with Connexion added and the first people API URL endpoint.  
version_3: This version contains the completed people API with all supported URL endpoints.  
version_4: This version contains the completed API and a single page web application to demonstrate it.  

<img src="https://github.com/peternortonuk/reference/blob/master/_images/API%20design%20for%20the%20people%20collection.PNG" width="600">
