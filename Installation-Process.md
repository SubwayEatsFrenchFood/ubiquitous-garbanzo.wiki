# Centos

Cockpit is included in CentOS 7.x

sudo yum install cockpit

sudo systemctl enable —now cockpit.socket

### firewall

sudo firewall-cmd --permanent --zone=public --add-service=cockpit
sudo firewall-cmd --reload

# Debian

Cockpit is included with Debian since version 10 but to get the latest enable the backports repository as root

. /etc/os-release
echo "deb http://deb.debian.org/debian ${VERSION_CODENAME}-backports main" > \
    /etc/apt/sources.list.d/backports.list
apt update

then install/update the package

apt install -t ${VERSION_CODENAME}-backports cockpit

# Ubuntu

Cockpit is included in Ubuntu 17.04 the latest from backports

. /etc/os-release
sudo apt install -t ${VERSION_CODENAME}-backports cockpit