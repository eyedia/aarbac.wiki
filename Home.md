Welcome to the aarbac wiki!

# What is AARBAC?

An Automated Role Based Access Control .NET framework which can automatically apply row & column level permissions on your SELECT,INSERT,UPDATE & DELETE Queries.For example, a read (or select) operation like this …

```sql
select * from Author
```
automatically may get converted to…

```sql
select AuthorId, Name, ZipCodeId from Author inner join Zipcode zc on zc.ZipCodeId = Author.ZipCodeId inner join City c on c.CityId = zc.CityId where c.Name = 'New York'
```

as user belongs to a role which allows him to see only 3 columns from author table and only allowed to see authors from New York city. And an update query like this…

```sql
update Author set Name = 'Eyedia', SSN = '999-99-9999' where AuthorId = 9999
```

may hit exception like User ‘abc’ does have permission to update table ‘Author’ but does not have permission to update column ‘SSN’

# What I need to get started?
1. Download the framework binaries from [Demo Folder](https://github.com/eyedia/aarbac/tree/master/Demo).
> Along with framework, the bundle includes rbac database(.mdf) with few users and roles of a sample "Books" application & the "Books" database. In real world you can use rbac.exe c to create rbac tables on your MS SQL Server, and then rbac.exe i to create instances for your application.
2. Run rbac.exe t o/b
> (t)est one(o) will test a hard coded query just to ensure everything is working. Or test batch(b) will parse test queries from .\Sample\Books\Test.csv & generate test result as test_out.csv on the same location.

You are all set, start playing with it.

