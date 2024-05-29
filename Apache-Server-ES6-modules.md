You basically need to create a <code>.htaccess</code> file in your server root directory,   
or extend your Apache config file with the following htaccess directive in order for the   
server to output files with the<code>.mjs</code> extension with the correct MIME type:

Add <code>mjs</code> to text/javascript : 
   
```bash
<IfModule mod_mime.c>
  AddType text/javascript js mjs
</IfModule>
```
   
For this to work, you need <code>mod_mime </code> to be installed and enabled on your server.