```
- src
  - constructor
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
  - wp-config.php
- wp-admin
- wp-content
- wp-includes
```

***`src > constructor`***

Place for your node modules and files configs like gulpfile.js, webpack.config.js, package.json, .npmrc and others you want.

***`src > themes`***

All your theme folders. Each theme need to be like above for work properly:

- Empty folders can be deleted
- You need to copy template files from "the-theme" folder
- App.js and App.scss can be empty

***`src > themes > YOUR_THEME > js`***

.js extension works good with ESM and the import resolve to your node modules.

***`src > themes > YOUR_THEME > scss`***

You can rename the folder to `sass` and your extension too for start working in SASS instead of SCSS.