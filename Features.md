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
## How get currently using sql database?
```java
//Use Dependency Injection to get api which you registered in Main class
ISQLDataBase currectSqlDataBase = main.getDataBaseApi().getCurrentSqlDataBase(); //The method return sql database which is currently used. 
```
