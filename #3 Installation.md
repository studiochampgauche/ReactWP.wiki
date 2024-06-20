1. Git clone this repo
2. Go to `src > constructor`
3. Install WordPress `npm run get:wp`
4. Install the Node Modules `npm i`
5. In `src` directory, duplicate `wp-config-sample.php` to `wp-config.php` and setup it
6. If is the first setup for your project, run `npm run build:dev` or `npm run build:watch:dev` in `src > constructor`. If not, continue watching with `npm run watch:dev`.
7. Start working

> [!IMPORTANT]
> If you have some problems with the command `npm run get:wp` or other commands. Please, use [Git Bash](https://git-scm.com/downloads) instead of your current terminal.

> [!WARNING]
> You need to run build command each time you add/edit a font or image that you want compress for the first time or you don't import in your JS File. When you import an image from your JS, the images is copied from your `src` directory to your theme without compression.