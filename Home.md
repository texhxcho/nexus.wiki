Welcome to the nexus wiki!

# Nexus Mirror 설정
maven settings.xml 에 아래 내용을 추가한다
~~~
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                      https://maven.apache.org/xsd/settings-1.0.0.xsd">
  <mirrors>
    <mirror>
      <id>anonymous</id>
      <mirrorOf>*</mirrorOf>
      <name>Local nexus repository.</name>
      <url>http://x.x.x.x:18081/nexus/content/groups/public/</url>
    </mirror>
  </mirrors>
  <servers>
    <server>
      <id>anonymous</id>
      <username>user01</username>
      <password>password01</password>
    </server>
    <server>
      <id>release</id>
      <username>user01</username>
      <password>password01</password>
    </server>
    <server>
      <id>snapshots</id>
      <username>user01</username>
      <password>password01</password>
    </server>
  </servers>
</settings>
~~~

maven project pom.xml 에 반드시 해당 서버 id 를 맞춰 준다.
~~~
<!-- Repository -->
<repositories>
  <repository>
    <id>anonymous</id>
    <url>http://x.x.x.x:18081/nexus/content/groups/public</url>
    <snapshots>
      <updatePolicy>always</updatePolicy>
    </snapshots>
  </repository>
</repositories>
~~~

**mirrors.mirror.id 와 servers.server.id 와 repositories.repository.id 가 모두 anonymous 로 일치해야 정상동작 한다.**
