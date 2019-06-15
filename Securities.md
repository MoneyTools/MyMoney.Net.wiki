

Thursday, February 09, 2012
12:41 AM

[Home](https://github.com/clovett/MyMoney.Net/wiki/Home)

You can view a list of your stocks, mutual funds and so on using the "Securities" View menu item.  The following view appears, and is where you can specify the **Type**  of the security.    The current price for Securities is automatically retrieved if you configure your [Stock Quote Service](https://github.com/clovett/MyMoney.Net/wiki/Stock%20Quote%20Services).  The "LastPrice" is the previous day's closing price and %Change is the daily change since the last download.

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Securities.png)

You can enter any type of security in here.  If Yahoo doesn't know what it is then you can enter the price details manually.  This view is also where you need to enter stock split information.  If you click the little triangle in the first column the stock split window appears:
![](https://github.com/clovett/MyMoney.Net/wiki/Images/Securities1.png)

Obviously you only need to go back as far as your first Buy transaction for each security.  The following web site can be a good source of stock split history information: [http://getsplithistory.com/](http://getsplithistory.com/)

**MyMoney**  does not currently keep any stock price history information, which helps keep your database smaller.  But it does mean it cannot show % change over different time ranges, nor can show historical graphs on your portfolio value.

You can use the filter button at the top of the view to list only securities that are currently held rather than all the securities you have owned in the past.
![](https://github.com/clovett/MyMoney.Net/wiki/Images/Securities2.png)

Lastly the CUSIP column may be important for automatically finding the right security when you download your statements.  For this to work you need to look up the CUSIP number for your security (you can sometimes find it the memo field or the Payee field - for a new security we haven't seen before).  You can then add the new security with that CUSPID and correct Name and Symbol, then future downloads will match that correctly.

[Home](https://github.com/clovett/MyMoney.Net/wiki/Home)






