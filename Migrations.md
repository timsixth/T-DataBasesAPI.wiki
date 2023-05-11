# Migrations - how it works?

### Getting started
```java
package pl.timsixth.test;

public class YourMainClass extends JavaPlugin{

   private IDataBaseApi api;
   
   @Override
   public void onEnable(){
      api = DatabasesApiPlugin.getApi(); 
     
     api.getMigrations().addMigration(...) //add new migration
     api.getMigrations().addMigrations(Arrays.asList(
     ...
     )) //add new migrations

     api.getMigrations().migrateAll();
   }
   
   public IDataBaseApi getDataBaseApi(){ //Get api which you registered in main class
      return api;
   }
}
```

### How to create new migration?
```java
package pl.timsixth.test.migrations;

@RequiredArgsConstructor //if you are using lombok
public class CreateUsersTableMigration implements ICreationMigration {

    private final ISQLDataBase currentDatabase;

    @Override
    public void up() throws SQLException {
        currentDatabase.getTableCreator()
                .createColumn("id", DataType.INT, 11, false)
                .primaryKey("id", true)
                .autoIncrement("id", true)
                .createColumn("name", DataType.VARCHAR, 40, true)
                .defaultValue("name", "test")
                .create("users_test");
    }

    @Override
    public String getTableName() {
        return "users_test";
    }

    @Override
    public int getVersion() {
        return 1; //You can't change this after the migration is gone
    }
}
```

### How to create new edit-migration?
```java
@RequiredArgsConstructor
public class AlterUsersTableMigration implements IEditionMigration {

    private final ISQLDataBase currentDatabase;

    @Override
    public void up() throws SQLException {
        currentDatabase.query("ALTER TABLE users_test ADD COLUMN password varchar(100) not null").executeUpdate();
    }

    @Override
    public String getTableName() {
        return "users_test";
    }

    @Override
    public int getVersion() {
        return 2;
    }
}
```


