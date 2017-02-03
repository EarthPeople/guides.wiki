# Standards
If starting a new project and no other standard is set, please use:
- [PSR-2](http://www.php-fig.org/psr/psr-2/)

# Security
Follow these steps in order to create a more secure installation of WordPress.

1. Use another table prefix than default `wp_`.
2. Username of admin should be `earthpeople` then generate password with 1password and save it in the shared EP vault. 
3. Create your own user account (username `firstname`) that you use regularly, with your own secure password.
4. Install [WP Limit Login Attempts](https://sv.wordpress.org/plugins/wp-limit-login-attempts/).
5. *Generate salt keys* and add them AT LEAST to the production `wp-config.php`.

# Plugins
We have a great collection of frequently used plugins here: https://github.com/EarthPeople/3rd-party-wp-plugins

## Base plugins
Kind of always needed and therefore good to add to any site.
- [Simple History](https://wordpress.org/plugins/simple-history/)
- [Regenerate Thumbnails](https://sv.wordpress.org/plugins/regenerate-thumbnails/)

# Project setup examples
## [Bedrock](https://github.com/roots/bedrock)
Modern WordPress stack that helps with great project structure and security. Isolated web root, manage dependencies with Composer, easy .env configuration etc. @vincentorback gillar, fråga om intresserad 👍 
