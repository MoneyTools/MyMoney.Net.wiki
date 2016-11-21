



    Sunday, July 21, 2013

    2:25 PM



The [Investment
Portfolio](https://github.com/clovett/MyMoney.Net/wiki/Investment Portfolio) report computes the cost basis of shares that you still own based
on when those shares were added to  your
money accounts, taking into account any stock splits that have been recorded
for those securities (see [Securities](https://github.com/clovett/MyMoney.Net/wiki/Securities)).  The [Tax
Report](https://github.com/clovett/MyMoney.Net/wiki/Tax Report) also computes long term and short term
capital gains based on those same Cost Basis calculations.



For
example, suppose you bought 100 shares of Microsoft stock on  1/1/2001

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Cost%20Basis.png)



Then
if you enter the correct stock split information you would have a 2 for 1 split
recorded on 2/18/2003:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Cost%20Basis1.png)



This
means the portfolio report will show the following:



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Cost%20Basis2.png)



Notice
the quantity is doubled because in today's terms the stock split means you now
own 200 shares.  Notice also the Unit
Cost shows the effective price you paid for those shares so $10 rather than $20
because of the split.



Now it
gets more interesting if you have several purchases on different dates each
with different cost basis, then you do a single sale to sell all your
holdings.  The sale has to record the
correct cost basis in order compute the correct long or short term capital
gains.



For
example, suppose you have this:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Cost%20Basis3.png)



Notice
this balances because of the stock split, so the portfolio report shows this:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Cost%20Basis4.png)



But
the capital gains tax report will report two separate events for the sale since
they have different dates acquired, and therefore different cost basis.   Notice the stock split also means the first
lot has half the acquisition price and therefore much higher gain.



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Cost%20Basis5.png)



**Transfers**

Now
transfers can make this even more interesting. 
Suppose you transferred those MSFT shares to a different account before
selling them.  Then the first account
will show this:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Cost%20Basis6.png)



And
the second account will show this:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Cost%20Basis7.png)



But
the original cost basis information has to flow over to the other account with
the "transfer".  So in this
case the Tax report will show the exact same thing.



**FIFO Rule**

Now in
computing the capital gains the assumption is made that when you sell some
stocks you want to sell from your oldest holdings first in order to minimize
capital gains taxes.  So the FIFO rule is
used in matching sales with purchases.



For
example, if you only sold 100 shares in the following example:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Cost%20Basis8.png)

then the tax report will show this:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Cost%20Basis9.png)



Notice
it has matched the 100 shares from the first lot that you purchased on
1/1/2001, because of the FIFO rule.

















