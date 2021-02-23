

Friday, August 26, 2011
10:19 PM

[Home](https://github.com/clovett/MyMoney.Net/wiki/Home) | [Investment Portfolio](https://github.com/clovett/MyMoney.Net/wiki/Investment%20Portfolio)

When you create an account of type "**Brokerage** " or "**Retirement** " the Transactions View changes to show some additional columns.  You will also see two tabs at the top, the first is the "activity" transactions, that you can edit.
The second provides a portfolio report.

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Investment%20Accounts.png)

The transaction columns are augmented with the ability to record Buy/Sell/Add/Remove activity with Securities (Stocks, Mutual Funds, etc). The following shows a Sell, a Buy and a deposit from "Dividends" :

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Investment%20Accounts1.png)

The quantity of shares bought or sold is the exact number of shares on that date.  Do **NOT**  adjust the numbers based on future stock splits.  That is taken care of automatically via the [Securities](https://github.com/clovett/MyMoney.Net/wiki/Securities) view.  The Balance in this view is just the cash balance, not the overall market value of the account.

The "**Activity** "  column provides the following dropdown:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Investment%20Accounts2.png)

### Add 
Is when stocks are transferred into an account.

### Remove 
Stocks are transferred out of an account.

### Buy
A buy transaction

### Sell
A sell transaction

### Dividend
Dividends are deposited.

### None
Everything else, from interested, to long and short term capital gains distributions, etc.  These will be identified by the Category field.

**Note** : this app does not yet support more complex types of investment activity with options.

### ViewBySecurity
You can view all the transactions associated with a single security by right clicking on a row and selecting "View Transactions By Security" or pressing F5.  This will produce a different view showing all activity with a single security, and a balance equal to the market value of your holdings, using unit price information, and taking stock splits into account.

This view has some additional columns:
![](https://github.com/clovett/MyMoney.Net/wiki/Images/Investment%20Accounts3.png)

The security may be held in multiple Accounts.  The FIFO column shows buy/sell activity (assuming FIFO rule). Then the remaining columns have the following meaning:
* **Units** : actual units involved in      the transaction only applicable to buy, sell, add or remove transactions.
* **Units A.S** .: units after any stock      splits
* **Holding** : running tally on total      units held (after stock splits)
* **Unit Price** : the price of this stock as      transacted, or the closing price for the day.
* **Price A.S** .: the effective price after      stock splits
* **Payment** : the cash paid for buy      transactions, or any other debit (like broker fees).
* **Deposit** : the cash deposited for sell      transactions and dividends
* **Balance** : the running balance of the      market value of stock held in this account.



### Portfolio Tab
Once the security information with stock splits is setup using the [Securities](https://github.com/clovett/MyMoney.Net/wiki/Securities) view and current prices are available (either downloaded automatically using [Stock Quote Services](https://github.com/clovett/MyMoney.Net/wiki/Stock%20Quote%20Services), or entered by hand in the Securities view), you can use the second tab of your Investment account called "Portfolio".  This tab provides a report just for this account listing the holdings in that account (ignoring similar holdings in other accounts).  See [Investment Portfolio](https://github.com/clovett/MyMoney.Net/wiki/Investment%20Portfolio) for details on what is in this report.


See also [Quick Search](https://github.com/clovett/MyMoney.Net/wiki/Quick%20Search) |[Filtering](https://github.com/clovett/MyMoney.Net/wiki/Filtering) |[Transfers](https://github.com/clovett/MyMoney.Net/wiki/Transfers) |[Splits](https://github.com/clovett/MyMoney.Net/wiki/Splits) |[Navigation](https://github.com/clovett/MyMoney.Net/wiki/Navigation) |[Keyboard](https://github.com/clovett/MyMoney.Net/wiki/Keyboard) | [Calculator](https://github.com/clovett/MyMoney.Net/wiki/Calculator)| [Merging](https://github.com/clovett/MyMoney.Net/wiki/Merging) | [Home](https://github.com/clovett/MyMoney.Net/wiki/Home) | [Investment Portfolio](https://github.com/clovett/MyMoney.Net/wiki/Investment%20Portfolio)




Created with OneNote.

