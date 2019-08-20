```xml
<build>
	<plugins>
		<plugin>
			<artifactId> maven-assembly-plugin</artifactId>
			<version>2.6</version>
			<configuration>
				<descriptors>
                                        <!-- assembly.xml所在路劲-->
					<descriptor>assembly/assembly.xml</descriptor>
				</descriptors>
			</configuration>
			<executions> <!-- 配置执行器 -->
				<execution>
					<id>make-assembly</id>
					<phase>package</phase> <!-- 绑定到package生命周期阶段上-->
					<goals>
						<goal>single</goal> <!--只运行一次-->
					</goals>
				</execution>
			</executions>
		</plugin>
	</plugins>
</build>

```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<assembly>
    <!-- 可自定义，这里指定的是项目环境 -->
    <id>/</id>

    <!-- 打包的类型，如果有N个，将会打N个类型的包 -->
    <formats>
        <format>tar.gz</format>
        <format>dir</format>
    </formats>

    <!--tar.gz压缩包下是否生成和项目名相同的根目录-->
    <includeBaseDirectory>false</includeBaseDirectory>

    <fileSets>
        <!--
            0755->即用户具有读/写/执行权限，组用户和其它用户具有读写权限；
            0644->即用户具有读写权限，组用户和其它用户具有只读权限；
        -->
        <!-- 将src/bin目录下的所有文件输出到打包后的bin目录中 -->
        <fileSet>
            <directory> bin</directory>
            <outputDirectory> bin </outputDirectory>
            <fileMode> 0755 </fileMode>
            <includes>
                <include>**.sh</include>
                <include>**.bat</include>
            </includes>
        </fileSet>

         <!--指定输出target/classes中的配置文件到config目录中-->
        <fileSet>
            <directory>${basedir}/target/classes</directory>
            <outputDirectory>config</outputDirectory>
            <fileMode>0644</fileMode>
            <includes>
                <include>application.yml</include>
                <include>application-${profileActive}.yml</include>
                <include>mapper/**/*.xml</include>
                <include>static/**</include>
                <include>templates/**</include>
                <include>*.xml</include>
                <include>*.properties</include>
            </includes>
        </fileSet>

        <!-- 将第三方依赖打包到lib目录中 -->
        <fileSet>
            <directory>${basedir}/target/lib</directory>
            <outputDirectory>lib</outputDirectory>
            <fileMode>0755</fileMode>
        </fileSet>

        <!-- 将项目启动jar打包到boot目录中 -->
        <fileSet>
            <directory>${basedir}/target</directory>
            <outputDirectory>boot</outputDirectory>
            <fileMode>0755</fileMode>
            <includes>
                <include>${project.build.finalName}.jar</include>
            </includes>
        </fileSet>
        <!-- 包含根目录下的文件 -->
        <fileSet>
            <directory>${basedir}</directory>
            <includes>
                <include>NOTICE</include>
                <include>LICENSE</include>
                <include>*.md</include>
            </includes>
        </fileSet>
    </fileSets>

    <dependencySets>
       <dependencySet>
            <!--是否把本项目添加到依赖文件夹下lib目录-->
            <useProjectArtifact>true</useProjectArtifact>
            <outputDirectory>lib</outputDirectory>
            <!--将scope为runtime的依赖包打包-->
            <!--<scope>runtime</scope>-->
       </dependencySet>
    </dependencySets>
</assembly>
```