# Tax Report

Wednesday,
February 08, 2012
12:29 AM

[Home](Home.htm)
 
You can associate
your categories with "Tax Categories" using the following field of
the Category Properties dialog:
![](Images/Tax%20Report.png)
 
The
tax categories are defined here: [http://turbotax.intuit.com/txf/TXF041.jsp](http://turbotax.intuit.com/txf/TXF041.jsp)
 
The following report
can be used to create a tax report which is then exportable to Turbo Tax:
![](Images/Tax%20Report1.png)
 
First you will be
prompted for the Year:
![](Images/Tax%20Report2.png)
 
In a few seconds you
will get the compiled report, starting with a button that will export a *.txf
file which can be imported into Turbo Tax.
 
![](Images/Tax%20Report3.png)
 
The report shows a summary for each category and each
account.  It also shows long term and
short term capital gains (See [Cost
Basis](Cost Basis.htm)) for any security sales you have in your
investment accounts.
 
To
import into Turbo Tax, use the Import menu to import “From Accounting Software” then pick “Other Financial Software (TXF
file), then click “Browse to Find File”
and click Import and wha-la.  The
following shows long term capital gains information imported from a txf file
(which saves a lot of typing):
 
![](Images/Tax%20Report4.jpeg)
 
 
 
 
Known bugs:
* 1099-DIV  “total
     dividend income” doesn’t import into TurboTax properly yet – that requires
     more work to fill out the total income versus qualified and non-qualified
     and so on which needs more information.  The work around is to just
     copy that information to turbo tax manually which is pretty easy to
     do.  It might work if you split each transaction to provide all the
     1099-DIV categories, but that is probably more work than is worth the
     effort.
* Window resizing is really
     slow when the Tax Report is visible for some reason, some sort of WPF flow
     document bug I suspect.  
 
[Home](Home.htm)
| [Cost
Basis](Cost Basis.htm)



 


