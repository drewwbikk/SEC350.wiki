## Web Server & Jump Box

Internal (default ports):
* SSH: 10.0.17.3
* Web: http://10.0.17.3/sec350/

External: 
* SSH (port = 2222): 192.168.4.31
* Web: http://192.168.4.31:8080/sec350/

## Splunk

Admin Username: admin

Admin Password: Same as other user logins (for my memory)

## VyOS

Enable SSH: `set service ssh listen-address <ip address>`

Set a password for a user: `set system login user [username] authentication plaintext-password [password]`

Note: The password will be stored encrypted once committed. 