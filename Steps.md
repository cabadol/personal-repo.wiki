1. Create the *mvn-repo* branch:  
  `$ git checkout -b mvn-repo`  
  `$ git push origin mvn-repo`  
2. Add credentials in maven settings:  
   `<server>`  
     `<id>github</id>`  
     `<password>976f81e5fdea326153bd867e0d4ff0eb73e3102a</password>`  
   `</server>`  
   The password is the *oauth-token* generated in `github->Settings->Applications->Personal Access Tokens`    
3. Create a *pom* with basic information:    
   `<?xml version="1.0" encoding="UTF-8"?>`  
   `<project xmlns="http://maven.apache.org/POM/4.0.0"`  
         `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`  
         `xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">`  
    `<modelVersion>4.0.0</modelVersion>`  
    `<groupId>es.cabadol</groupId>`  
    `<artifactId>personal-repo</artifactId>`  
    `<version>1.0-SNAPSHOT</version>`  
    `<packaging>pom</packaging>`  
    `<build>`  
        `<plugins>`  
            `<plugin>`    
                `<groupId>com.github.github</groupId>`    
                `<artifactId>site-maven-plugin</artifactId>`    
                `<version>0.10</version>`  
                `<configuration>`    
                    `<message>Personal libraries</message>`  
                    `<noJekyll>true</noJekyll>`  
                    `<outputDirectory>/Users/cabadol/.m2/tmp-repository</outputDirectory>`  
                    `<branch>refs/heads/mvn-repo</branch>`  
                    `<includes>`  
                        `<include>**/*</include>`  
                    `</includes>`  
                    `<merge>false</merge>`  
                    `<repositoryName>personal-repo</repositoryName>`  
                    `<repositoryOwner>cabadol</repositoryOwner>`  
                    `<server>github</server>`  
                `</configuration>`  
                `<executions>`  
                    `<execution>`  
                        `<goals>`  
                            `<goal>site</goal>`  
                        `</goals>`  
                        `<phase>deploy</phase>`  
                    `</execution>`  
                `</executions>`  
            `</plugin>`  
        `</plugins>`  
    `</build>`  
    `<distributionManagement>`  
        `<repository>`  
            `<id>internal.repo</id>`  
            `<name>Temporary Staging Repository</name>`  
            `<url>file://${project.build.directory}/mvn-repo</url>`  
        `</repository>`  
    `</distributionManagement>`  
`</project>`  
4. Deploy  
   `$ mvn clean deploy`  
5. Add this branch as maven repository:  
`<repositories>`  
    `<repository>`  
        `<id>YOUR-PROJECT-NAME-mvn-repo</id>`  
        `<url>https://raw.github.com/YOUR-USERNAME/YOUR-PROJECT-NAME/mvn-repo/</url>`  
        `<snapshots>`  
            `<enabled>true</enabled>`  
            `<updatePolicy>always</updatePolicy>`  
        `</snapshots>`  
    `</repository>`  
`</repositories>`  
