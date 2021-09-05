```
cls && mvn eclipse:clean eclipse:eclipse  
cls && mvn dependency:tree  
cls && mvn dependency:resolve -Dclassifier=sources && mvn dependency:resolve -Dclassifier=javadoc && mvn eclipse:clean eclipse:eclipse  
cls && mvn -e -DskipTests=true -Dmaven.javadoc.skip=true clean install  
cls && mvn -e -Dmaven.test.skip=true -Dmaven.javadoc.skip=true clean install  
```

```
mvn archetype:generate -DgroupId=com.github.ramkumarant -DartifactId=eclipse-project-setup-helper -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.4 -DinteractiveMode=false
```

```
set MAVEN_OPTS=-agentlib:jdwp=transport=dt_socket,address=8000,server=y,suspend=n
```