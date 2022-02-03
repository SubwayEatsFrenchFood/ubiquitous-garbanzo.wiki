# Installing Graylog
* We have several prereqs to configure before having Graylog working the following will walk you through that 
### Install java
sudo yum install java-11-openjdk-headless.x86_64
### Mongod
* Create the file /etc/yum.repos.d/mongodb-org.repo  
>Put the following into mongodb-org.repo  
“[mongodb-org-4.2]  
name=MongoDB Repository  
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/  
gpgcheck=1  
enabled=1  
gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc”  

Install MongoDB using the following command  
> Sudo yum install mongodb-org

Use the following commands to start MongoDB  
>sudo systemctl daemon-reload  
sudo systemctl enable mongod.service  
sudo systemctl start mongod.service  
sudo systemctl --type=service --state=active | grep mongod

### Elasticsearch
First install the elastic gpg key with  
> Rpm –import https://artifacts.elastic.co/GPG-KEY-elasticsearch  

Then create the file /etc/yum.repos.d/elasticsearch.repo and fill it with the following contents  
> [elasticsearch-7.x]  
name=Elasticsearch repository for 7.x packages  
baseurl=https://artifacts.elastic.co/packages/oss-7.x/yum  
gpgcheck=1  
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch  
enabled=1  
autorefresh=1  
type=rpm-md  

Followed by sudo yum install elasticsearch-oss.

Then modify the Elasticsearch config file setting the clustername to graylog,   
additionally add action.auto_create_index: false to the end of the file.

* Then use the following to start Elasticsearch  
>sudo systemctl daemon-reload  
sudo systemctl enable elasticsearch.service  
sudo systemctl restart elasticsearch.service  
sudo systemctl --type=service --state=active | grep elasticsearch  

### Graylog
Install graylog using the following commands  
> sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm  
sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins (if get errors run individually)

Edit config file /etc/graylog/server/server.conf  
ExtraPassieWordie  
Add a password to the password_seceret field (MAKE SURE PASSWORD IS 16+ CHARACTERS)  
and add a root_password_sha2 field  
To create root_password_sha2 run  
>echo -n "Enter Password: " && head -1 </dev/stdin | tr -d '\n' | sha256sum | cut -d" " -f1  
 

>sudo systemctl daemon-reload  
sudo systemctl enable graylog-server.service  
sudo systemctl start graylog-server.service  
sudo systemctl --type=service --state=active | grep graylog  

Access the graylog server using the web and navigate to the systems/input menu with the following parameters
> allow_override_date: true  
bind_address: 0.0.0.0
expand_structured_data: false  
force_rdns: false  
number_worker_threads: 2   
override_source: "<"empty">" (without "")  
port: 1514  
recv_buffer_size: 262144  
store_full_message: true  

Be sure to enable 1514/udp on log01's firewall   
>sudo firewall-cmd --add-port=1514/udp --permanent  
sudo firewall-cmd --reload  
sudo firewall-cmd --list-all  

On web01 edit the /etc/rsyslog.d/sec350.conf and add the outbound port 1514  
>user.notice @172.16.50.5:1514  
authpriv.* @172.16.50.5:1514  
