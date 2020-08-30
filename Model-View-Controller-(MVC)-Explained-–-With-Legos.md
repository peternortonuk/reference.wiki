[https://realpython.com/the-model-view-controller-mvc-paradigm-summarized-with-legos/](https://realpython.com/the-model-view-controller-mvc-paradigm-summarized-with-legos/)

<img src="https://github.com/peternortonuk/reference/blob/master/_images/Model%20View%20Controller%202.PNG" width="600">

### Summary  
1. A user requests to view a page by entering a URL.
2. The application matches the URL to a predefined **route**.
3. The **controller action** associated with the route is called.
4. The controller action uses the **models** to retrieve all of the necessary data from a database, places the data in an array, and loads a **view**, passing along the data structure.
5. The **view** accesses the structure of data and uses it to render the requested page, which is then presented to the user in their browser.