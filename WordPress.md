# Standards
- [PSR-2](http://www.php-fig.org/psr/psr-2/)

# Security
Follow these steps in order to create a more secure installation of WordPress.

1. Use another table prefix than default `wp_`.
2. Username of admin should be `earthpeople` then generate password with 1password mha and save it in the shared EP vault. 
3. Create your own user account (username `firstname`) with your own secure password, that you use regularly.
4. Install [WP Limit Login Attempts](https://sv.wordpress.org/plugins/wp-limit-login-attempts/).