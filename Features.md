## Getting started
```java
package pl.timsixth.test;

public class YourMainClass extends JavaPlugin{

   private IDataBaseApi api;
   
   @Override
   public void onEnable(){
      api = DatabasesApiPlugin.getApi(); //Register api in your main class
   }
   
   public IDataBaseApi getDataBaseApi(){ //Get api which you registered in main class
      return api;
   }
}
```
## How to get currently used sql database?
```java
//Use Dependency Injection to get api which you registered in Main class
ISQLDataBase currectSqlDataBase = main.getDataBaseApi().getCurrentSqlDataBase(); //The method return sql database which is currently used. 
```
## How to check which database is typed in config.yml?
```java
//Use Dependency Injection to get api which you registered in Main class
IConfigFile config = main.getConfig();
DataBaseType dataBaseType = config.getDataBaseType(); //The method return type of database which is typed in config.yml
``` 
## Which methods has the MySql class and how do these methods work ? 
```java
  openConnection() //Opens a connection to mysql database
  getConnection()  //Get the connection of mysql database
  query() //Execute synchronize query.
  getAsyncQuery() //The method is not avaiable is this version, but thanks to this method you can execute query async
  //You have four methods to use (insert,update,select,delete)
  getTableCreator() //The method is not avaiable is this version, but due to this method you can create table by the use of methods which are in ITable 
  //interface    
``` 
## How to create table by the use of methods which is avaiable in ITable interface?
This feature comming soon.<br/>
More description when this feature will avaiable. 
```java
  currectSqlDataBase.getTableCreator()
  .createColumn("id", DataType.INT, 11, false) 
  .createColumn("username", DataType.VARCHAR, 30, false)
  .createColumn("password", DataType.VARCHAR, 60, false)
  .autoIncrement("id",true)
  .primaryKey("id",true)
  .create("users"); 
```