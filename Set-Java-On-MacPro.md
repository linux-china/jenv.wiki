#### 1. download and install
```
axel -n 10 http://download.oracle.com/otn-pub/java/jdk/8u40-b26/jdk-8u40-macosx-x64.dmg?AuthParam=...
```

#### 2. find where installed
```
/usr/libexec/java_home -v 1.8
```
> /Library/Java/JavaVirtualMachines/jdk1.8.0_40.jdk/Contents/Home

#### 3. link and set
```
cd 
ln -s /Library/Java/JavaVirtualMachines/jdk1.8.0_40.jdk/Contents/Home/ .jenv/candidates/java/1.8.0_40
jenv default java 1.8.0_40 
```
> Default java version set to 1.8.0_40
