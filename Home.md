# Welcome to the T-DataBasesAPI wiki!

## About of libray
T-DataBasesApi is a libray to manage database in your spigot plugin.<br/>
The libray works on versions from 1.8.8 to 1.18.2.<br/>
The libray supporting SQL databases MySql and Sqlite (Supporting more databases comming soon).

## [Features](https://github.com/timsixth/T-DataBasesAPI/wiki/Features)
1. The plugin connects to database which you type in config.yml.
You don't have to configure database connection. 
2. Sync executing query.
3. Async executing query. (Comming soon)
4. Manage the connection to database like close, open, get.
5. Table creator. You don't have to write sql code which creates e.g. MySql table. (Comming soon)

## Adding Dependency

Maven
 
```xml
<repositories>
  <repository>
     <id>jitpack.io</id>
     <url>https://jitpack.io</url>
   </repository>
</repositories>
  
<dependency>
  <groupId>com.github.timsixth</groupId>
  <artifactId>T-DataBasesAPI</artifactId>
  <version>v1.0</version>
</dependency>
```

Gradle
```gradle
allprojects {
   repositories {
	maven { url 'https://jitpack.io' }
	}
}
  dependencies {
	implementation 'com.github.timsixth:T-DataBasesAPI:v1.0'
}
```
## Configuration 

config.yml<br/>
Note: Type must be written in uppercase e.g. SQLITE,MYSQL.
```yml
hostname: 'localhost'
username: 'root'
password: ''
database: 'servertestowy'
port: 3306
type: MYSQL
```