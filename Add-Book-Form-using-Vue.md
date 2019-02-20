The 'Add Book' functionality consists of two pages. One, index.html imports needed Vue and Axios frameworks via CDN links. A simple form is used that asks the user to enter a book title, a description, and author, then to click a submit button. This script is tied to the second file, Vue.JS.

Vue.JS creates a new Vue instance and creates blank parameters for title, description, author and errors. The one method called 'processForm' creates a new JSON element for the title, description and author (this can be can viewed using Inspect Element). It then connects to an API using axios.post. The api then sends back data acknowledging the connection (this data can be viewed in inspect element. 

After the submit button is clicked a 'Processing' message appears for the user. After the API responds with the data, a 'Book information submitted' message appears for the user. 

See code at link below:
[https://github.com/MerryFairyTalesAD440/UX-UI/tree/AddBookUsingVue](https://github.com/MerryFairyTalesAD440/UX-UI/tree/AddBookUsingVue)

Deployment location on Azure:
https://nathansprint2.z13.web.core.windows.net/

Link to pull request:
https://github.com/MerryFairyTalesAD440/UX-UI/pull/17