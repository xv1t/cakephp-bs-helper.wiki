![](https://raw.githubusercontent.com/wiki/xv1t/cakephp-bs-helper/img/Bake-with-CakePHP2.png)

# Bootstrap CSS Helper for CakePHP 2

Tested Bootstrap CSS Version: [3.3.7](http://getbootstrap.com/)

Tested CakePHP version: [2.9.9](https://book.cakephp.org/2.0/en/index.html)

Before, recommended to understand CakePHP and Bootstrap CSS
1. CakePHP https://book.cakephp.org/2.0/en/index.html
2. Bootstrap CSS http://getbootstrap.com/

# Install
Put file `bsHelper.php` into your project `View/Helper` dir.

Add links for the libraries of Bootstrap CSS fro your project http://getbootstrap.com/getting-started/#download-cdn

# Example use
In your view `.ctp` file put, use `bs` alias with `$this` word, for example
```php
<?php
  echo $this->bs->btn("Button1");
```
