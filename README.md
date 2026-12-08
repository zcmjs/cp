<plugin>
  <groupId>org.codehaus.mojo</groupId>
  <artifactId>properties-maven-plugin</artifactId>
  <version>1.2.1</version>
  <executions>
    <execution>
      <phase>initialize</phase>
      <goals>
        <goal>read-project-properties</goal>
      </goals>
      <configuration>
        <files>
          <file>src/main/resources/application.properties</file>
        </files>
      </configuration>
    </execution>
  </executions>
</plugin>


<configuration>
  <url>${spring.datasource.url}</url>
  <username>${spring.datasource.username}</username>
  <password>${spring.datasource.password}</password>
  <driver>org.postgresql.Driver</driver>
  <changeLogFile>src/main/resources/liquibase/changelog.xml</changeLogFile>
</configuration>
