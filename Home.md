If there is any question, please send email to our support#tbsdtv.com . Your comments and advice will be highly appreciated.

### **Downloading and building**

`git clone https://github.com/tbsdtv/media_build.git`  
`git clone --depth=1 https://github.com/tbsdtv/linux_media.git -b latest ./media`  
`cd media_build`  
`make dir DIR=../media`  
`make allyesconfig`  
`make -j4`  
`sudo make install`  
`sudo reboot`  

### **Firmware**
`wget http://www.tbsdtv.com/download/document/linux/tbs-tuner-firmwares_v1.0.tar.bz2`  
`sudo tar jxvf tbs-tuner-firmwares_v1.0.tar.bz2 -C /lib/firmware/`  

### **Upgrading sources and re-installing**
`~ $ cd media`  
`~/media $ git remote update`  
`~/media $ git pull`  
`~/media $ cd ../media_build`  
`~/media_build $ git remote update`  
`~/media_build $ git pull`  
`~/media_build $ make`  
`~/media_build $ sudo make install`  
`(now you can reboot or unload/reload modules manually:)`  
`~/media_build $ sudo reboot`  

**Optionaly needed if not installed already**

If you build fails with the message

`Can't locate Proc/ProcessTable.pm in @INC (you may need to install the Proc::ProcessTable module)`

Install the missing perl module

`sudo apt-get install libproc-processtable-perl`

**Currently supported cards:**
<table>
    <tr> <th>ASI</th><th>Cards</th></tr>
    <tr> <td> </td><td>TBS690A</td></tr>
</table>

<table>
    <tr> <th>HDMI</th><th>Cards</th></tr>
    <tr> <td> </td><td>TBS6301</td></tr>
</table>

<table>
    <tr> <th>DVB-S/S2</th><th>Cards</th></tr>
    <tr> <td>PCI-E</td><td> </td></tr>
    <tr> <td> </td><td>TBS6922</td></tr>
    <tr> <td> </td><td>TBS6922SE</td></tr>
    <tr> <td> </td><td>TBS6902</td></tr>
    <tr> <td> </td><td>TBS6903</td></tr>
    <tr> <td> </td><td>TBS6980</td></tr>
    <tr> <td> </td><td>TBS6981</td></tr>
    <tr> <td> </td><td>TBS6982</td></tr>
    <tr> <td> </td><td>TBS6983</td></tr>
    <tr> <td> </td><td>TBS6984</td></tr>
    <tr> <td> </td><td>TBS6985</td></tr>
    <tr> <td> </td><td>TBS6904</td></tr>
    <tr> <td> </td><td>TBS6905</td></tr>
    <tr> <td> </td><td>TBS6908</td></tr>
    <tr> <td> </td><td>TBS6909</td></tr>
    <tr> <td> </td><td>TBS6991SE</td></tr>
    <tr> <td> </td><td>TBS6910</td></tr>
    <tr> <td>USB</td><td> </td></tr>
    <tr> <td> </td><td>TBS5920</td></tr>
    <tr> <td> </td><td>TBS5922</td></tr>
    <tr> <td> </td><td>TBS5922SE</td></tr>
    <tr> <td> </td><td>TBS5925</td></tr>
    <tr> <td> </td><td>TBS5927</td></tr>
    <tr> <td> </td><td>TBS5980</td></tr>
    <tr> <td> </td><td>TBS5990</td></tr>
    <tr> <td>PCI</td><td> </td></tr>
    <tr> <td> </td><td>TBS8922</td></tr>
</table>

<table>
    <tr> <th>DVB-T/T2/C</th><th>Cards</th></tr>
    <tr> <td>PCI-E</td><td> </td></tr>
    <tr> <td> </td><td>TBS6220</td></tr>
    <tr> <td> </td><td>TBS6221</td></tr>
    <tr> <td> </td><td>TBS6280</td></tr>
    <tr> <td> </td><td>TBS6281</td></tr>
    <tr> <td> </td><td>TBS6281SE</td></tr>
    <tr> <td> </td><td>TBS6284</td></tr>
    <tr> <td> </td><td>TBS6285</td></tr>
    <tr> <td> </td><td>TBS6290SE</td></tr>
    <tr> <td> </td><td>TBS6205</td></tr>
    <tr> <td> </td><td>TBS6209</td></tr>
    <tr> <td>Mini PCI-E</td><td> </td></tr>
    <tr> <td> </td><td>TBS7220</td></tr>
    <tr> <td>USB</td><td> </td></tr>
    <tr> <td> </td><td>TBS5220</td></tr> 
    <tr> <td> </td><td>TBS5880</td></tr>
    <tr> <td> </td><td>TBS5881</td></tr>
    <tr> <td> </td><td>TBS5280</td></tr>
    <tr> <td> </td><td>TBS5281</td></tr>
</table>

<table>
    <tr> <th>ATSC</th><th>Cards</th></tr>
    <tr> <td>PCI-E</td><td> </td></tr>
    <tr> <td> </td><td>TBS6704</td></tr>
</table>

<table>
    <tr> <th>ISDB-T</th><th>Cards</th></tr>
    <tr> <td>PCI-E</td><td> </td></tr>
    <tr> <td> </td><td>TBS6814</td></tr>
</table>


<table>
    <tr> <th>Multi-Standard</th><th>Cards</th></tr>
    <tr> <td>PCI-E</td><td> </td></tr>
    <tr> <td> </td><td>TBS6522</td></tr>
    <tr> <td> </td><td>TBS6528</td></tr>
    <tr> <td> </td><td>TBS6590</td></tr>
    <tr> <td>USB</td><td> </td></tr>
    <tr> <td> </td><td>TBS5520SE</td></tr>
    <tr> <td> </td><td>TBS5580</td></tr>
</table>


 



### **FAQ:**
1./bin/sh: 1: lsdiff: not found  
`sudo apt-get install patchutils`  

2.you may need to install the Proc::ProcessTable module  
`sudo apt-get install libproc-processtable-perl`  

3.fatal error: drx39xyj/drx39xxj.h: No such file or directory  
`mkdir -p v4l/drx39xyj`  
`cp v4l/drx39xxj.h v4l/drx39xyj/ `  

4.Can not find the 6909 firmware  
`wget http://www.tbsdtv.com/download/document/linux/dvb-fe-mxl5xx.fw`   
`cp dvb-fe-mxl5xx.fw  /lib/firmware/` 

5.If you find module load errors like "module has wrong symbol version" means that there still are old modules from your previous media tree installation (usually duplicated modules in two different places).  
` sudo rm -rf /lib/modules/``uname -r``/kernel/drivers/media/*`

6.Cannot use CONFIG_CC_STACKPROTECTOR_STRONG: -fstack-protector-strong not supported by compiler  
`sudo add-apt-repository ppa:ubuntu-toolchain-r/test`  
`sudo apt-get update`  
`sudo apt-get install gcc-4.9 g++-4.9`  
`sudo rm /usr/bin/gcc`  
`sudo ln -s /usr/bin/gcc-4.9 /usr/bin/gcc` 

7.make[2]: gcc: Command not found
`sudo apt-get install gcc`  

### **For CentOS 7 please try like this**  
1.update to new kernel  
`#rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org`  
`#rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-2.el7.elrepo.noarch.rpm`  
`#yum --enablerepo=elrepo-kernel install kernel-lt-devel kernel-lt -y`  
`#grub2-set-default 0`  

2.Restart to load the new kernel and install gcc unzip  
`#yum -y install gcc`  
`#yum -y install unzip`  
`#reboot`  

3.Install some library  
`#yum -y install perl-devel perl-ExtUtils-CBuilder perl-ExtUtils-MakeMaker`  
`#yum -y install patchutils`  
`#yum -y install patch`  

4.Install the SHA  
`#wget https://sourceforge.net/projects/moiproamd/files/Files/Digest-SHA-5.93.tar.gz/download -O Digest-SHA-5.93.tar.gz`  
`#tar xvf Digest-SHA-5.93.tar.gz`  
`#cd Digest-SHA-5.93`  
`#perl Makefile.PL`  
`#make && make install`  

5.Install Perl  
`#wget https://sourceforge.net/projects/moiproamd/files/Files/perl-proc-processtable-master.zip/download -O perl-proc-processtable-master.zip`  
`#unzip perl-proc-processtable-master.zip`  
`#cd perl-proc-processtable-master`  
`#perl Makefile.PL`  
`#make && make install`  

6.Start install the open source driver  
Then start install the driver.  


Please refer to LinuxTV wiki page for more info about the build process:
[LinuxTV Wiki](http://www.linuxtv.org/wiki/index.php/How_to_Obtain,_Build_and_Install_V4L-DVB_Device_Drivers)

In addition to following the above instructions, TBS6980/1/4 owners will need to put a copy of the [CX24117 firmware](https://github.com/tbsdtv/linux_media/wiki/CX24117-firmware) in /lib/firmware/

***
[Installing and Upgrading](https://github.com/tbsdtv/linux_media/wiki/Installating)

[IR receiver](https://github.com/tbsdtv/linux_media/wiki/IR-receiver)
***