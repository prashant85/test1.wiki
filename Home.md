# Building Apache ZooKeeper

Apache ZooKeeper version 3.5.1 has been successfully built and tested for Linux on z Systems. The following instructions can be used for RHEL 7.1/6.6 and SLES 12/11.

### Version
3.4.6

_**General Notes:**_ 	 
_When following the steps below please use a standard permission user unless otherwise specified._

### Section 1: Install the following dependencies
*	git
*	ant
*	ant-junit
*	cppunit-devel
*	cppunit-devel-doc
*   gcc-c++
*   make
*   autoconf
*   libtool


For RHEL 7.1/6.6:
```
sudo yum install --nogpgcheck -y \
	git \
	ant \
	hostname \
	ant-junit \
	cppunit-devel \
	cppunit-doc \
	hamcrest-javadoc \
	hamcrest-demo \
	hamcrest

sudo yum groupinstall -y "Development tools"
```

For SLES11:
```
sudo zypper refresh
sudo zypper install -y git \
	gcc-c++ \
	make \
	tar \
	java-1_7_0-ibm \
        java-1_7_0-ibm-devel \
	libcppunit-devel \
	libtool

```

For SLES12:
```
sudo zypper install -y git \
	ant \
	ant-junit \
	cppunit-devel \
	cppunit-devel-doc \
	gcc-c++ \
	make \
	autoconf \
	libtool 

```

### Install the following additional dependencies for RHEL6.6 and SLES11 (Upgrade the version of automake and autoconf)

		mkdir /<SOURCE_DIR>/
		cd /<SOURCE_DIR>/

For RHEL6.6:

        sudo yum install -y wget tar

For SLES11:

		sudo zypper install -y wget tar
		cd /<SOURCE_DIR>/
        wget http://ftp.gnu.org/gnu/m4/m4-1.4.17.tar.xz && tar xf m4-1.4.17.tar.xz
        cd /<SOURCE_DIR>/m4-1.4.17 && sudo ./configure &&  sudo make && sudo make install
		
        cd /<SOURCE_DIR>/
        wget http://archive.apache.org/dist/ant/binaries/apache-ant-1.9.3-bin.tar.gz
        tar zxf apache-ant-1.9.3-bin.tar.gz    
    
        export ANT_HOME=/<SOURCE_DIR>/apache-ant-1.9.3
        export PATH=$PATH:$ANT_HOME/bin
    
For SLES11 and RHEL6.6:
		
		cd /<SOURCE_DIR>/
        wget http://ftp.gnu.org/gnu/autoconf/autoconf-2.69.tar.xz
        tar xf autoconf-2.69.tar.xz
        cd /<SOURCE_DIR>/autoconf-2.69
        ./configure && make && sudo make install
        
		cd /<SOURCE_DIR>/
        wget http://ftp.gnu.org/gnu/automake/automake-1.12.tar.xz
        tar xf automake-1.12.tar.xz
        cd /<SOURCE_DIR>/automake-1.12
        ./configure && make && sudo make install && sudo cp automake /usr/bin/
    




### Section 2: Build and install ZooKeeper
1. Get the source

		cd /<SOURCE_DIR>/
        git clone https://github.com/apache/zookeeper
        

2. Install requirements for Build and test case

        cd /<SOURCE_DIR>/zookeeper/
       
        git checkout tags/release-3.4.6

        ant compile_jute
	
        cd /<SOURCE_DIR>/zookeeper/src/c
	
        ACLOCAL="aclocal -I /usr/share/aclocal" autoreconf -if

    
        ./configure && make && sudo make install
    
        sudo make distclean
	
3. Build and test ZooKeeper

        cd /<SOURCE_DIR>/zookeeper/
        ant jar
        ant test    [optional]
* Note: User can ignore intermittent test-case failures as it does not effect the functionality

## References:

        https://zookeeper.apache.org/

		
