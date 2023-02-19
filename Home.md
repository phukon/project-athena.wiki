The **main.js** is a JavaScript file that contains the main logic for the front-end of the application. It imports several modules from the components directory to perform various tasks, such as fetching articles from the backend, querying the question paper, and displaying a popup.

# Modules Imported
### The following modules are imported from the components directory:

* `popup.js`: contains the showPopup() function that displays a popup
* `fetchArticles.js`: contains the fetchArticles(PROJECT_ID, DATASET) function that fetches articles from the backend
* `fetchQuestionPaper.js`: contains the queryQuestionPaper(PROJECT_ID, DATASET, type) function that queries the question paper based on the selected branch and semester
* `resourcePage.js`: contains the queryResourcePage(PROJECT_ID, DATASET) function that queries the resource page
# Interaction
## The following interaction logic is implemented in this file:

### Mobile Nav Toggle
When the user clicks on the navigation toggle button (with ID `nav-toggle-button`), the navigation menu is toggled by setting the toggled attribute of the nav element to true or false. The transitionable attribute is also set to true to enable the transition effect. If the window width is smaller than 800 pixels, the transitionable attribute is set to false to disable the transition effect.

### Slideshow
The file contains code for a slideshow. The slideshow is implemented using two event listeners that listen for clicks on elements with the class `handleLeftClick` and `handleRightClick`. The active slide is determined by the activeIndex variable, which is initially set to 0. When the user clicks on the left or right arrow, the `activeIndex` is updated and the current slide and the next slide are identified using the `data-index` attribute. The data-status attribute of the slides is updated to animate the transition between the two slides.

## Headless CMS

### Three queries
Three queries are implemented to retrieve data from the backend. The first query retrieves data for the resources page by calling the `queryResourcePage()` function. The second query retrieves articles from the backend by calling the `fetchArticles()` function and displays a popup by calling the `showPopup()` function. The third query retrieves the question paper based on the selected branch and semester. The type parameter is determined by the user's input, which is stored in the sessionStorage. The `queryQuestionPaper()` function is called to retrieve the data.

That's it! This documentation should provide a brief overview of the functionality and logic implemented in the` main.js` file.