Code Igniter Installation Set Up
***
* Download CI
* Copy index.html (from application folder into root folder)
* Edit ht access file with these contents
`<IfModule mod_rewrite.c>`

`#   For security reasons, Option followsymlinks cannot be overridden.`
`#   Options +FollowSymLinks`
    `Options +SymLinksIfOwnerMatch`
    `RewriteEngine on`

    `# Send request via index.php`
    `RewriteCond %{REQUEST_FILENAME} !-f`
    `RewriteCond %{REQUEST_FILENAME} !-d`
    `RewriteRule ^(.*)$ index.php/ [L]`

`</IfModule>`

* Set base_url in application->config->cinfig.php and remove index.php from $config['index_page']='index.php';
* Configure database.php in application->config->database.php with your database credintials
* Create controller ,Models and views
 Sample Code for Login
***
1.Contoller
* create controller
`if (!defined('BASEPATH'))`
    `exit('No direct script access allowed');`
`class Login extends CI_Controller {`
`}`