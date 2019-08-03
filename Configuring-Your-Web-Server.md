* Required basic functionality for PHP script execution
* Permissions for data folder
## Example Configuration For Lighttpd

    server.modules += ( "mod_rewrite", "mod_redirect" )

    # Suunto Movescount Replacement
    #
    $SERVER["socket"] == ":443" {
    	$HTTP["host"] == "uiservices.movescount.com" {
    		url.rewrite-once = (
    			"^/([^/]+)/(.*)"	=> "/movescount/uiservices/$1.php/$2"
    		)
    	}
    	$HTTP["host"] == "www.movescount.com" {
    		url.rewrite-once = (
    			"^/(auth|services)(.*)"	=> "/movescount/www/$1.php$2",
    			"^/(.*)"		=> "/movescount/www/$1"
    		)
    	}
    }
