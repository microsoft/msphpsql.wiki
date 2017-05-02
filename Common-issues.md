## Mac OS X
If you like to install the latest version of PHP 7.1.x, please unlink the older versions of PHP first. For example, 

`brew unlink php56`

`brew unlink php70`

If on the other hand you already have an older version of PHP 7.1.x installed, such as PHP 7.1.0, and now the latest is PHP 7.1.4, then you will need to `brew upgrade --cleanup php71` (likewise with PHP 7.0.x).

If `brew install php70 --with-pear` or `brew install php71 --with-pear` fails, one possible reason is you have pear installed previously but not using `brew`. In this case, you can uninstall pear or simply install PHP using brew without the `--with-pear` option. Then, after PHP is successfully installed, take the following steps to install pear:

`curl -O http://pear.php.net/go-pear.phar`

`sudo php -d detect_unicode=0 go-pear.phar`

You will see a list of options of where to install pear, so
1. Type `1` and hit `return`
2. Type `/usr/local/pear`

The above step changes the installation base for pear. Then the next step is to change where pear's binaries go:
1. Type `4` and hit `return`
2. Type `/usr/local/bin`

After these two options have been configured, press `return` to install pear. When the installation is complete, type `pear version` and see if it's linked with the latest PHP version (`php -v`). For details, please read the [Getting PEAR package](http://pear.php.net/manual/en/installation.getting.php).

If you have problems with pear/pecl, this [checking if PEAR works](http://pear.php.net/manual/en/installation.checking.php) might help.

## Linux
