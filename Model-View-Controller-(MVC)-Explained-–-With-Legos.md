[https://realpython.com/the-model-view-controller-mvc-paradigm-summarized-with-legos/](https://realpython.com/the-model-view-controller-mvc-paradigm-summarized-with-legos/)

<img src="https://github.com/peternortonuk/reference/blob/master/_images/Model%20View%20Controller%202.PNG" width="600">

### Routes  
Each route is associated with a controller - more specifically, a certain function within a controller, known as a **controller action**. So when you enter a URL, the application attempts to find a matching route, and, if it’s successful, it calls that route’s associated controller action.

### Models and Controllers  
Within the controller action, two main things typically occur:  
1. the **models** are used to retrieve all of the necessary data from a database; and 
2. that data is passed to a **view**, which renders the requested page. 
The data retrieved via the models is generally added to a data structure (like a list or dictionary), and that structure is what’s sent to the view.

### Views  
Finally, in the view, that structure of data is accessed and the information contained within is used to render the HTML content of the page the user ultimately sees in their browser.

***
# Summary  
So a more detailed, technical summary of the MVC request process is as follows:
1. A user requests to view a page by entering a URL.
2. The application matches the URL to a predefined **route**.
3. The **controller action** associated with the route is called.
4. The controller action uses the **models** to retrieve all of the necessary data from a database, places the data in an array, and loads a **view**, passing along the data structure.
5. The **view** accesses the structure of data and uses it to render the requested page, which is then presented to the user in their browser.