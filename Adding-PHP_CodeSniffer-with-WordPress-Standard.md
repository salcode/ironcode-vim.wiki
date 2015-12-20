## Install PHP_CodeSniffer

```
pear install PHP_CodeSniffer
```

## Install WordPress coding standards

Install the code standards in `wpcs` in your home directory.

```
git clone https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards.git ~/wpcs
```

Configure CodeSniffer to look for the WordPress Coding Standards in the correct directory

```
phpcs --config-set installed_paths ~/wpcs
```

## Confirm CodeSniffer is setup properly with the WordPress Coding Standards

```
phpcs -i
```

The output should look something like,

```
The installed coding standards are MySource, PEAR, PHPCS, PSR1, PSR2, Squiz, Zend, WordPress, WordPress-Core, WordPress-Docs, WordPress-Extra and WordPress-VIP
```

## Add the Syntastic Plugin
