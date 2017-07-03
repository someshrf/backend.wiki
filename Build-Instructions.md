[wampserver download](http://www.wampserver.com/en/)
**Build Instructions**
  
  _Installing WampServer_
     
    
    * Download WampServer latest version.
    * Run the installation process. Choose your default browser
    * Check if WampServer is working by going to "http://localhost" in your chosen browser
    *  Remove the ; at beginning of line to enable:
           error_reporting = E_ALL ^ E_DEPRECATED 
       Log PHP errors :       
           error_log = "c:/wamp/logs/php_error.log"
       Increase maximum size of POST data :
           post_max_size = 50M 
       Increase maximum allowed size :
           upload_max_filesize = 50M 
     * Tick rewrite_module.
         WampServer Icon ->Apache ->Apache modules ->rewrite_module
     * WampServer icon needs to be green in color
