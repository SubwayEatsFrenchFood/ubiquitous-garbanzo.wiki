# Centos
## adding new sudo user / setting host name
* useradd spencer
* passwd spencer
* usermod -aG wheel spencer
* hostname web01-spencer

* Use nmtui to configure connections

## Configuring http
* sudo yum -y update
* sudo yum -y install epel-release
* sudo yum -y upgrade
* sudo yum -y install httpd
* sudo systemctl start httpd --now
* sudo systemctl status httpd

## Configuring firewall
* sudo firewall-cmd --add-port=80/tcp --permanent
* sudo firewall-cmd --add-port=443/tcp --permanent
* sudo firewall-cmd --reload
* sudo firewall-cmd --list-all

# Rsyslog on Log01
* sudo firewall-cmd --add-port=514/tcp --permanent
* sudo firewall-cmd --add-port=514/udp --permanent
* sudo firewall-cmd --reload
* sudo firewall-cmd --list-all

* sudo vim /etc/rsyslog.conf
* uncomment variables below #provides UDP syslog reception
* uncomment variables below #provides TCP syslog reception
* :wq

* sudo systemctl restart rsyslog
* sudo netstat -tupan | grep 514

## Rsyslog on web01
* echo "user.notice @172.16.50.5" | sudo tee -a /etc/rsyslog.d/sec350.conf
* vim /etc/rsyslog.d/sec350.conf
* sudo systemctl restart rsyslog
* logger -t TESTFROMWEB01TOLOG01
