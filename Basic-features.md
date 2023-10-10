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
  getAsyncQuery() //Thanks to this method you can execute query async
  getTableCreator() //Due to this method you can create table by the use of methods which are in ITable interface   
``` 
## How to create table by the use of methods which is avaiable in ITable interface?
```java
mysql.getTableCreator()
  .id()
  .createColumn("name", new VarcharDataType(20), false) //create column with varchar data type
  .defaultValue("name", "test12") //set default value
  .createColumn("date1", DataTypes.DATE, false) //create column with date data type
  .defaultValue("date1", "2020-10-09")
  .createColumn("datetime1", DataTypes.DATETIME, false) //create column with datetime data type
  .defaultValue("datetime1", "2020-11-01 20:10")
  .createColumn("boolean1", DataTypes.BOOLEAN, false) //create column with boolean data type
  .defaultValue("boolean1", true)
  .createColumn("double1", DataTypes.DOUBLE, false) //create column with double data type
  .defaultValue("double1", 20.3)
  .createTable("test2");
```