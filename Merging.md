

Tuesday, November 6, 2012
11:21 PM

[Home](https://github.com/clovett/MyMoney.Net/wiki/Home) | [Online Banking](https://github.com/clovett/MyMoney.Net/wiki/Online%20Banking) | [Bank Accounts](https://github.com/clovett/MyMoney.Net/wiki/Bank%20Accounts)

If you have setup [Online Banking](https://github.com/clovett/MyMoney.Net/wiki/Online%20Banking) then newly downloaded transactions will be automatically merged with your database.   Even if you rename the payee the merge will still happen because it is based on a hidden "FID" field received from your bank or credit card company.  But sometimes these "FID" fields are reset and this can result in duplicate transactions.

For example, in the following we see a duplicate transaction for $11.73 to Panera.  When you select a transaction the program searches for possible nearby duplicates, in this case it found one and when this happens a dark blue connector appears on the right connecting the possible duplicate transactions.

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Merging.png)

In this case if you agree it is a duplicate you can click the "Merge" button and the transactions will be merged.  You can do the same operation using drag/drop.

The transactions are merged in a way that tries to preserve any information that you might have entered in each transaction.  For example, if you added a Category on one, and a Memo on the other, both of these edits will be preserved.

If you know these are not duplicates, you can click the "(x)" button instead, and this will remember your selection so it won't prompt you again.

[Home](https://github.com/clovett/MyMoney.Net/wiki/Home) | [Online Banking](https://github.com/clovett/MyMoney.Net/wiki/Online%20Banking) | [Bank Accounts](https://github.com/clovett/MyMoney.Net/wiki/Bank%20Accounts)





Created with OneNote.

