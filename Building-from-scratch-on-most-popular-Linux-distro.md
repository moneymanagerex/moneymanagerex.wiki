#How to build and install mmex (development release)
1. Install required packages/dependences
<table>
<tr><th>Debian/Ubuntu</th><th>CentOS-7</th><th>SuSe</th></tr>
<tr><td nowrap>sudo apt-get install g++-multilib<br>
sudo apt-get install automake<br>
sudo apt-get install python-dev<br>
sudo apt-get install libgtk-3-dev<br>
sudo apt-get install webkitgtk-3.0<br>
sudo apt-get install lintian<br>
sudo apt-get install git<br>
sudo apt-get install subversion</td>
<td nowrap>yum groupinstall "Development Tools" -y<br>
yum install python-devel libcanberra-devel<br>
yum install PackageKit-gtk3-module -y<br>
# Intall EPEL so you can get few other dependencies<br>
yum install epel-release -y<br>
yum install webkitgtk-devel bakefile -y<br>
<br>
# Disable Selinux<br>
sed -i 's/\(^SELINUX=\).*/\SELINUX=disabled/' /etc/sysconfig/selinux<br>
sed -i 's/\(^SELINUX=\).*/\SELINUX=disabled/' /etc/selinux/config<br>
setenforce 0<br></td>
<td nowrap>zypper se -t pattern devel<br>
zypper install python-devel libcanberra-devel<br>
TBC
zypper install install subversion<br>
<br>
</td></tl>
</table>