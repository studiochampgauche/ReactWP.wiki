***#1.*** Your entry point is App.js

***#2.*** When App.js can call window.onload, we initialize the PageScroller.js.

***#3.*** Right after PageScroller.js, we call the Loader.js file. At this time, you can decide to remove the `await new Loader();` and initialize other codes or use the promise for create a prealoader based on sources downloading (or not and just fake it).

***#4*** When the promise is done, we launch the PageTransitor.js file. Use the onStart method of this file for clear your preloader. Use the onLeave, onEnter method for create nice page transitions between your pages.