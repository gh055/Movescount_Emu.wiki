## Example Configuration For dnsmasq
    # Replace "192.168.2.1" by the address of your web server
    # on which MovesCount_Emu is installed
    
    address=/movescount.com/suunto.com/192.168.2.1

## Example Configuration for /etc/hosts
    # Replace "192.168.2.1" by the address of your web server
    # on which MovesCount_Emu is installed
    
    192.168.2.1   uiservices.movescount.com
    192.168.2.1   www.movescount.com
    192.168.2.1   www.suunto.com

## Notes For Mac OS Users
* To ensure that your changed DNS settings become active immediately under Mac OS, either
  * log out and log in again, **or**
  * Open *Terminal* and run the command `sudo killall -HUP mDNSResponder`