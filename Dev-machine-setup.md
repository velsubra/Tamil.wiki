### Prerequisites
* Java (1.7 or 1.8)
* Maven (works with [homebrew](http://brew.sh/) `brew install maven`)

### Steps to run app
* Make sure to switch to `develop` branch after cloning the repository.
`git checkout develop`
* The following steps are tested with JDK 1.7 and 1.8. However, if you want to get it running with Java 8, you might have to make a couple of changes
 * add `javax.xml.accessExternalSchema = all` to `path_to_jdk1.8/jre/lib/jaxp.properties` file to avoid [SAXParseException](http://stackoverflow.com/questions/23011547/webservice-client-generation-error-with-jdk8) . Alternatively mvn clean install -Djavax.xml.accessExternalSchema=all also builds

 * add the configuration to [disable doclint](http://stackoverflow.com/questions/15886209/maven-is-not-working-in-java-8-when-javadoc-tags-are-incomplete) while generating javadocs for `tamil-word` module
```
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-javadoc-plugin</artifactId>
    <version>2.9</version>
    <executions>
        <execution>
            <id>attach-javadocs</id>
            <goals>
                <goal>jar</goal>
            </goals>
            <configuration>
                <additionalparam>-Xdoclint:none</additionalparam>
            </configuration>
        </execution>
    </executions>
</plugin>
```
* mvn clean install
* Once you see "Application [GrizzlyContext] is ready to service requests. Root: [/xyz]" hit `http://localhost:8080/xyz/index.html` to get started.