# Library Management System

A Java Swing application for tracking books, members, loans, and return dates in MySQL.

## Run on Windows

1. Install JDK 21 and MySQL 8 or newer. Start MySQL, then run [schema.sql](database/schema.sql) in MySQL Workbench. It creates the `student` database and the `books`, `members`, and `borrows` tables. Add at least one book and member row to try borrowing. The schema intentionally contains no personal records.
2. Create a `lib` directory in the repository root. Download the JAR files for [JCalendar 1.4](https://central.sonatype.com/artifact/com.toedter/jcalendar/1.4) and [MySQL Connector/J 9.3.0](https://central.sonatype.com/artifact/com.mysql/mysql-connector-j/9.3.0) into it.
3. Open PowerShell in the repository root. Set your local MySQL credentials and run the application:

```powershell
$env:LIBRARY_DB_URL = 'jdbc:mysql://localhost:3306/student'
$env:LIBRARY_DB_USER = 'your-mysql-user'
$env:LIBRARY_DB_PASSWORD = 'your-mysql-password'

javac -encoding UTF-8 -cp 'lib/*' -d out (Get-ChildItem src/database/*.java).FullName
java -cp 'out;lib/*' database.LibMainPage
```

The app opens a Swing window. Select a book, enter a matching member ID and name, then choose a return date to record a loan. The MySQL user needs read and write access to the `student` database. Set the environment variables again in each new PowerShell session.

[Browse the Java source](src/database)
