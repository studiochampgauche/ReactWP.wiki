***#1.*** Your entry point is App.js

***#2.*** When App.js can call window.onload, we initialize the Loader.js. At this time, you can decide to remove the `await new Loader();` and initialize other codes or use the promise for create a prealoader based on sources downloading (or not and just fake it).

***#3*** When the promise is done, the PageScroller.js is initiate. You can call it before Loader if you want.

***#4*** Just after the PageScroller.js, we launch the pageTransitor.js file. Use the onStart method of this file for clear your preloader. Use the onLeave, onEnter method for create nice page transitions between your pages.