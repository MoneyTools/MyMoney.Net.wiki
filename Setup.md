



    Wednesday, February 08, 2012

    11:39 PM



[Home](https://github.com/clovett/MyMoney.Net/wiki/Home)





[**MyMoney.exe**](http://vteam.com/MyMoney/download/MyMoney.application) is a .NET 4.0 application for
managing personal finances.  It is
automatically [updated](https://github.com/clovett/MyMoney.Net/wiki/Updates)
with the latest features and fixes.



When you first
launch the app you will be greeted with a setup dialog where you can choose the
type of data store you want to use.  You
will see three SQL options, and two XML file options.  See detailed [Comparison](https://github.com/clovett/MyMoney.Net/wiki/Setup)
below on these options.



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Setup.png)



**SQL Lite** and **SQL
CE** options provide databases stored in a single file.  The file is portable so you can move it with
you or store it on a folder that gets synchronized across your machines
automatically.  You can add a password to
encrypt the file so if anyone steals the file they will not be able to read
what is in it.



If you are opening
an existing database using File.Open then you need to ensure you provide the
correct password, otherwise you might see an error message like this, which is
the result of a failed decryption.

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Setup1.png)



The SQL CE option is
only available if you have the [Microsoft SQL
Server Compact Edition 4.0](http://www.microsoft.com/download/en/details.aspx?id=17876) package installed whereas the **SQL Lite** option requires no additional setup.



The **SQL Server** option allows you to store your
financial records in a full SQL server database.  You can download a free SQL server from
Microsoft called "SQL Express" or you can use the SQL Local Database
that comes with Visual Studio.  While **MyMoney** does not support more than one user at
a time, SQL server allows that database to be accessed from any machine on your
network.  It is also faster than SQL CE
and supports Backup/Restore procedures and can have multiple user accounts. The
SQL version might also be interesting to developers who want to extend this
application.



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Setup2.png)



The **XML File** option stores your data in a plain
text XML file. This is the least secure, and every save operation is a lot
slower than if you use the SQL database options since it has to write out the
entire data set each time.   The XML
format is also larger than the other formats.



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Setup3.png)



The **Binary XML** format is a compressed, optionally
encrypted XML format, so it is more secure, but every save operation is still a
lot slower than if you use the SQL database options since it has to write out
the entire data set each time you save whereas the SQL database are able to
update just the changes you made (since that's mostly what a database is for
after all).



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Setup4.png)



You can change your
mind later and select a different database format using the File "Save
As" menu item where you will see the following choices:



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Setup5.png)



This will prompt you
for a new password, which you can leave blank if you want, but that is not
recommended.

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Setup6.png)



To open a password
protected file on another machine you must provide the same password that was
used to save it.  The password is saved
in your local settings so you don't have to keep typing it in.  But this convenience could also help you
forget the password. 



**Comparison **



The following is a
performance comparison between the **Save**
time of various formats, the time is in milliseconds, and this is using a
realistic dataset (15 years worth of data for a family of 5):



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Setup7.png)



The SQL formats are
smarter about saving only what has changed, which is typically a tiny
percentage of the overall database, which is why they are typically just a few
milliseconds.  So day to day usage is
much nicer if you pick a SQL option.  SQL
Lite is the preferred choice because no additional setup is required.



The following shows
the file sizes for the same data set stored in the different formats.  



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Setup8.png)



The SQL CE and SQL
Lite formats are limited to 2 gigabytes. 
But if 15 years for a family of 5 fits in under 10 megabytes, it is
unlikely you will hit that limit in your lifetime, since you'd have to live
about 3000 years to run out of space on SQL CE and about 8500 years to run out
of space on SQL Lite.  



The above dataset
contains 26,000 transactions, which is about 1700 per year.   If you are running a small business with
much higher transaction rates  then you
should consider using a full "SQL Server" database.  **Note**:
the free "SQL Express" and "Local DB" versions of SQL
Server are also limited to 2 gigabytes.  



The Binary XML file
is small because it is encrypted (assuming you provide a password).  XML compresses very well, even better than
SQL binary data.  This is the reason
Office uses a compressed XML format also. 
But, as always, it is a classic space/time trade off since binary XML
also has the slowest **Save** time.



Next step, see [Welcome](https://github.com/clovett/MyMoney.Net/wiki/Welcome)
| [Home](https://github.com/clovett/MyMoney.Net/wiki/Home)













