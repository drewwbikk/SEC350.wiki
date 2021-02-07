## IP Assignment

![](https://user-images.githubusercontent.com/70914096/107132823-51276080-68b0-11eb-9c1b-19acf285c3d9.png)

## Default Passwords

![](https://user-images.githubusercontent.com/70914096/107132836-7f0ca500-68b0-11eb-85f0-6bd4b466eb4c.png)

***

## Useful Tips: 

* VyOS: Remember to `commit` and `save` everything done in `configure` mode. 
* CentOS Firewall Commands: 
```
firewall-cmd --reload
firewall-cmd --permanent --add-port=<port/protocol> #ex: 80/tcp
firewall-cmd --permanent --add-service=<service> # ex: http
```
* Install Apache
```
sudo yum -y install httpd
systemctl start httpd
systemctl enable httpd
```
* Configure Logs to be sent
   * Create a .conf file in /etc/rsyslog.d with this line: `user.notice @<ip to send logs to>`