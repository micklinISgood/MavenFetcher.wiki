Installation, [download](http://maven.apache.org/download.cgi)
```
unzip apache-maven-3.3.9-bin.zip
```
	
```
vim ~/.bash_profile
```
Append bin's location to ~/.bash_profile

```
export PATH= +pwd+ /apache-maven-3.3.9/bin:$PATH
``` 
update bash_profile
```
source ~/.bash_profile
```
You should see version info from this command
```
mvn -v
```

```java
Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-10T16:41:47+00:00)
Maven home: /home/ec2-user/apache-maven-3.3.9
Java version: 1.7.0_111, vendor: Oracle Corporation
Java home: /usr/lib/jvm/java-1.7.0-openjdk-1.7.0.111.x86_64/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "4.4.16-27.56.amzn1.x86_64", arch: "amd64", family: "unix"
```
Try the maven-exec-plugin. From there:
```
mvn exec:java -Dexec.mainClass="com.example.Main"
```
This will run your class in the JVM. You can use -Dexec.args="arg0 arg1" to pass arguments.

If you're doing this regularly, you can add the parameters into the pom.xml as well:
```html
<plugin>
  <groupId>org.codehaus.mojo</groupId>
  <artifactId>exec-maven-plugin</artifactId>
  <version>1.2.1</version>
  <executions>
    <execution>
      <goals>
        <goal>java</goal>
      </goals>
    </execution>
  </executions>
  <configuration>
    <mainClass>com.example.Main</mainClass>
    <arguments>
      <argument>foo</argument>
      <argument>bar</argument>
    </arguments>
  </configuration>
</plugin>
```