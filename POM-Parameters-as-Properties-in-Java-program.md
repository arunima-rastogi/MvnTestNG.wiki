Access maven properties defined in the pom

Use the "properties-maven-plugin" to write specific pom properties to a file at compile time, and then read that file at run time.

Step 1:  Define properties in pom.xml
======================================


     <properties>

          <name>${project.name}</name>   
      
          <version>${project.version}</version>

          <foo>bar</foo>
     </properties>

Here we have defined three properties "name", "version" and "foo"

Step 2: Configure "properties-maven-plugin" in pom.xml
========================================================

        <plugin>
            <groupId>org.codehaus.mojo</groupId>
            <artifactId>properties-maven-plugin</artifactId>
            <version>1.0.0</version>
            <executions>
                <execution>
                    <phase>generate-resources</phase>
                    <goals>
                        <goal>write-project-properties</goal>
                    </goals>
                    <configuration>
                        <outputFile>${project.build.outputDirectory}/my.properties</outputFile>
                    </configuration>
                </execution>
            </executions>
        </plugin>

Step 3: Read pom properties in your Java code as follow:
===========================================================

import java.io.IOException;
import java.util.Properties;

public class PomProperties {

	public static void main(String[] args) throws ClassNotFoundException, IOException {
		Class cls = Class.forName("PomProperties");
		ClassLoader cLoader = cls.getClassLoader();
		java.io.InputStream is = cls.getResourceAsStream("my.properties");
		java.util.Properties p = new Properties();
		p.load(is);
		String name = p.getProperty("name");
		String version = p.getProperty("version");
		String foo = p.getProperty("foo");

		System.out.println(name + version + foo);
	}

}
