[https://realpython.com/the-model-view-controller-mvc-paradigm-summarized-with-legos/](https://realpython.com/the-model-view-controller-mvc-paradigm-summarized-with-legos/)

<img src="https://github.com/peternortonuk/reference/blob/master/_images/Model%20View%20Controller%202.PNG" width="600">

### Routes  
Each route is associated with a controller - more specifically, a certain function within a controller, known as a controller action. So when you enter a URL, the application attempts to find a matching route, and, if it’s successful, it calls that route’s associated controller action.

### Models and Controllers  
Within the controller action, two main things typically occur: the models are used to retrieve all of the necessary data from a database; and that data is passed to a view, which renders the requested page. The data retrieved via the models is generally added to a data structure (like a list or dictionary), and that structure is what’s sent to the view.

### Views  
Finally, in the view, that structure of data is accessed and the information contained within is used to render the HTML content of the page the user ultimately sees in their browser.