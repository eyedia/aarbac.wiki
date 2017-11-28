### Getting started with sample
1. Create an console Application
2. Get [aarbac](https://www.nuget.org/packages/aarbac.NET/) from nuget.
3. Additionally, the package will contain these:
    1. books.mdf - A sample "Books" application database with some valid data in it. Assume this as your own application and you want to provide row,column level permission along with screen entitlements to your users.
    2. rbac.mdf - The rbac database with 20 users and 3 roles of "Books" application preloaded.
    3. test.txt - One sample query of "Books" application.
    4. test.csv - Few sample queries(select, insert, update, delete) of "Books" applicaition.
    5. AarbacSamples.cs will contain the sample code, and thanks to nuget, which will automatically add the cs into your project. You are all set, just type this:
```cs
new AarbacSamples().BookStoreTestOne();
Console.Read();
```
Above code will test a query from test.txt. This will ensure everything is good, the .mdf files are attached correctly. Mostly .mdf attachment related issues may occure here, just troubleshoot as you regularly do. Alternatively you can attach the .mdfs manually into your SQL Server instance and change the connection strings in the config file. Check out the test_result.txt (the output) along with test.txt (the input).

Alright...interesting, huuuh?! Try this out then...
```cs
new AarbacSamples().BookStoreTestBatch();
Console.Read();
```
This code will parse all queries from test.csv and store parsed queries into test_result.csv. Study all the input queries and parsed queries to get feel of aarbac framework. Start playing around.

---
### Getting started with real world
1. Get [aarbac](https://www.nuget.org/packages/aarbac.NET/) from nuget.
2. As you may have guessed, you don't need .mdf, .ldf, test.csv, test.txt files. So feel free to delete those, or keep as is.
3. Go to command prompt of the package folder and run aarbac.exe to...

    1. Create aarbac repository (4 aarbac tables will be created on new database or your existing database)
    2. For each of your applications, you need to create:
        1. aarbac instance. This operation will extract metadata of your application database and insert into rbac table, which will be used to create roles.
        3. Create users & roles.
   
---
### aarbac REST API
aarbac comes with REST APIs to perform various administrative operations to maintain:
1. aarbac instances
2. roles & entitlements
3. users & user parameters
4. engine - test various queries. A good place for your developers to test queries. Be careful this is not meant for production release.

---
### aarbac Windows Application
aarbac windows application can be used for testing; you can test a single query or multiple queries. It also allows developers to modify the rule & entitlements xmls, hence not suitable for end users.  If you want to contribute, [please visit contributor page.](https://github.com/eyedia/aarbac/wiki/Contributors)

---
### aarbac Web User Interfacev (Admin pages)
aarbac does __not__ have web interface. Basically you need to develop an user interface & call aarbac APIs to perform various operations. If you want to contribute, [please visit contributor page.](https://github.com/eyedia/aarbac/wiki/Contributors)
