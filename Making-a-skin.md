Skins let you modify your forum's visual appearance..

### Creating a new skin file
All skins are stored within the `skins/` folder, so to create a new one just make a new folder in there. Within that, `skin.php` contains the code that'll actually make the skin work. Looking at Plastic's `skin.php` file, it adds CSS files with `$this->eso->addCSS()`.

Quite dramatic changes can be done purely by editing the CSS, but if you require even bigger changes to be made, you can override the HTML in the `views/` folder. You need to copy and paste the view file that you want to override into your skin's folder, and in `skin.php` (below where the CSS files are specified), add the following line:

```php
$this->registerView("nameOfView.view.php", "skins/YourSkin/nameOfView.view.php");
```

### Choosing your skin
1. Log into your forum and click `Skins`.
2. In the `Add a new skin section`, click `Browse` to select the skin archive you previously downloaded, then click `Add skin`.
3. Click on the picture of the newly-added skin to activate it.