```
- src
  - built
  - themes
    - the-theme
	  - fonts
	  - images
	  - js
	    - App.js
	  - scss
	    - App.scss
	  - template
	    - inc
		  - template-parts
		    - front-page.php
			- maintenance.php
	    - front-page.php
		- index.php
		- style.css
  - wp-config-sample.php
- wp-admin
- wp-content
- wp-includes
```

***`src > built`***
Place for your node modules and files configs like gulpfile.js, webpack.config.js, package.json, .npmrc and others you want.

***`src > themes`***
All your theme folders. Each theme need to be like above for work properly:

- Empty folders can be deleted
- You need to copy template files from "the-theme" folder
- App.js and App.scss can be empty