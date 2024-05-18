1. Git clone this repo
2. Go to `src > built`
3. Install WordPress `npm run get-wordpress`
4. Install your Node Modules `npm i`
5. In `src` directory, duplicate `wp-config-sample.php` to `wp-config.php` and setup it
6. If is the first setup for your project, run `npm run prod` or `npm run prod-watch` in `src > built`. If not, continue watching with `npm run watch`.
7. Start working

> [!IMPORTANT]
> If you have some problems with the command `npm run get-wordpress` or other commands. Please, use [Git Bash](https://git-scm.com/downloads) instead of your current terminal.

> [!WARNING]
> You need to run prod command each time you add/edit a font or image that you want compress for the first time or you don't import in your JS File. When you import an image from your JS, the images is copied from your `src` directory to your production theme without compression.