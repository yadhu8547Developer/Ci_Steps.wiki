Code Igniter Installation Set Up
***

1. * Download CI
2. * Copy index.html (from application folder into root folder)
3. * Edit ht access file with these contents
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
 
 