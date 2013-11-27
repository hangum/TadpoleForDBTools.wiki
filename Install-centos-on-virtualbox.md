### 1. VirtualBox 다운로드

### 2. Centos-6.4-i386-bin-DVD1.iso 다운로드
> http://ftp.neowiz.com/centos/6.4/isos/i386/

### 3. VirtualBox에 CentOS 설정

### 4. CentOS에 개발도구 설치하기
* JDK 1.6 
> yum -y install java*openjdk
> yum -y install java-devel
> yum install gcc-c++.
> install protoc : https://code.google.com/p/protobuf/downloads/list
--
./configure
make
make check
make install

참고
https://groups.google.com/forum/#!topic/protobuf/Ohx2itKQePA

**VM에서 network가 안될경우 네트워크 설정에서 'NAT' -> 포트 포워딩 설정에서 '80' 포트 추가**

* Apache Hadoop 1.1.2
> wget http://archive.apache.org/dist/hadoop/core/hadoop-1.1.2/

* Apache Hive 0.12.0
> wget http://apache.tt.co.kr/hive/hive-0.12.0/
> https://cwiki.apache.org/confluence/display/Hive/GettingStarted

* Apache Tajo
> http://wiki.apache.org/tajo/GettingStarted

* Maven
> wget http://apache.tt.co.kr/maven/maven-3/3.1.1/binaries/apache-maven-3.1.1-bin.zip
