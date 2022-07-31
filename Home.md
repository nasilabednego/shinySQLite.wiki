Hello everyone!
shinySQLite is a great  package that enables  shiny app developers and users to integrate SQLite database  in their projects.
With shinySQLite, you can create data frames directly in shiny or upload data and store in the database. You can also interactively edit, use and share your data files in the database. 
To install shinySQLite package in R, run the following command (ensure you first install devtools):

```devtools::install_github('nasilabednego/shinySQLite')```

Once you have the package installed run,
 
```library(shinySQLite) 
  runshinySQLite(dbname='')```
 
Or you can quickly  launch and use the demo app  by running,
 
```shinySQLite::runshinySQLite(dbname='')```

Enter any dbname and enjoy! Anytime you call the same dbname, you will find all your db activities stored. 
