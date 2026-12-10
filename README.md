# Library Management System

A Java Swing application for tracking books, members, loans, and return dates in MySQL.

## Run on Windows

1. Install JDK 21 and MySQL 8 or newer. Run [schema.sql](database/schema.sql) in MySQL Workbench to create the `student` database and its tables. Add book and member rows to try the loan workflow.
2. Create a `lib` directory in the repository root and place [JCalendar 1.4](https://central.sonatype.com/artifact/com.toedter/jcalendar/1.4) and [MySQL Connector/J 9.3.0](https://central.sonatype.com/artifact/com.mysql/mysql-connector-j/9.3.0) JARs in it.
3. Set your MySQL connection settings and run the application from PowerShell.

```powershell
$env:LIBRARY_DB_URL = 'jdbc:mysql://localhost:3306/student'
$env:LIBRARY_DB_USER = 'your-mysql-user'
$env:LIBRARY_DB_PASSWORD = 'your-mysql-password'

javac -encoding UTF-8 -cp 'lib/*' -d out (Get-ChildItem src/database/*.java).FullName
java -cp 'out;lib/*' database.LibMainPage
```

[Browse the Java source](src/database)
