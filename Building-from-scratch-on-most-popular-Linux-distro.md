#How to build and install mmex (development release)
1. Install required packages/dependences
<table>
<tr><th>Debian/Ubuntu</th><th>CentOS-7</th></tr>
<tr><td nowrap>sudo apt-get install g++-multilib<br>
sudo apt-get install automake<br>
sudo apt-get install python-dev<br>
sudo apt-get install libgtk-3-dev<br>
sudo apt-get install webkitgtk-3.0<br>
sudo apt-get install lintian<br>
sudo apt-get install git</td>
<td nowrap>`yum groupinstall "Development Tools" -y`<br>
`yum install python-devel libcanberra-devel`<br>
`yum install PackageKit-gtk3-module -y`<br>
# Intall EPEL so you can get <br>few other dependencies<br>
`yum install epel-release -y`<br>
`yum install webkitgtk-devel bakefile -y`<br>
</td>
</tr>
</table>

<table>
<tr><th>Arch</th><th>SuSe</th></tr>
<tr>
<td nowrap>
sudo pacman -S git<br>
sudo pacman -S automake<br>
sudo pacman -S gettext<br>
sudo pacman -S python<br>
sudo pacman -S python-sphinx<br>
</td>
<td nowrap>`zypper se -t pattern devel`<br>
`zypper install python-devel libcanberra-devel`<br>

`zypper install install subversion`<br>
</td></tr>
</table>

<div>
Download, build and install bakefile (optional)
`cd ~/Development
wget http://sourceforge.net/projects/bakefile/files/bakefile/0.2.9/bakefile-0.2.9.tar.gz
tar xfz bakefile-0.2.9.tar.gz
cd bakefile-0.2.9
./configure && make 
sudo make install`
</div>

<div>
# Disable Selinux for CentOS<br>
`sed -i 's/\(^SELINUX=\).*/\SELINUX=disabled/' /etc/sysconfig/selinux<br>
sed -i 's/\(^SELINUX=\).*/\SELINUX=disabled/' /etc/selinux/config<br>
setenforce 0<br>
`
</dev>

2. Install wxWidgets 3.1.0 or higher
<table>
<tr><th>Debian/Ubuntu</th><th>CentOS-7</th><th>SuSe</th></tr>
<tr><td nowrap><br>
<td></td><td></td></tl>
</table>

4. Get mmex source<br>
`mkdir ~/Development && cd ~/Development`<br>
`git clone https://github.com/moneymanagerex/moneymanagerex`<br>
`cd moneymanagerex`<br>
`git submodule update --init`<br>

- now mmex binary may be builded by next command:<br>
    `mkdir release`<br>
    `./bootstrap`<br>
    `cd release`<br>
    `../configure LIBS="-ldl"`<br>
    `make`<br>