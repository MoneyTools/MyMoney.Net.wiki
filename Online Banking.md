

Friday, August 26, 2011
10:27 PM

[Home](https://github.com/clovett/MyMoney.Net/wiki/Home)

Once you have setup online banking, downloading statements for all your accounts is as simple as pressing this button on the main menu bar:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Online%20Banking.png)

If your bank is in the [OFX Bank List](https://github.com/clovett/MyMoney.Net/wiki/OFX Bank List) then chances are MyMoney can automatically download statements for you using the OFX protocol over a secure sockets (SSL) channel.  You can sign up for online banking features using the “**Download Accounts** ” menu item on the accounts panel context menu, or on the top level Online menu.  

If you are not sure you trust the internet for this sort of thing, please see [OFX Security](OFX%20Security&ection-id={34AD5074-F79D-4ED9-A4FE-E1BC6B2761EA}&age-id={F16CFC57-A461-4E8F-8450-F9C71E6CF679}&nd&ase-path=https://d.docs.live.net/8be02e1f61cabe84/Money%20Specs/Documentation.one) for more information.

This takes you to the following Online Accounts dialog.  This dialog fetches known banks that support online banking (otherwise known as **OFX** ) and shows a list in the Name field dropdown.  

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Online%20Banking1.png)

Find your bank in this list and then click “**C** **onnect…”.**   If your bank is not listed here you may need to call and find out what the OFX Address is, and the Institution Name and ID.  Sometimes you can search the web and get the information from other financial software packages.  If you still have a copy of Quicken lying around it has log files that contain this information.

When you connect, if anything goes wrong you will see a message like this. 

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Online%20Banking2.png)

In this case I need to call my bank and ask for the online banking feature to be enabled.   If you have other problems connecting to your bank, then check  the [Known OFX Issues ](https://github.com/clovett/MyMoney.Net/wiki/Known OFX Issues)for more information.

If the “**Connect** ” step works then it will show you the information returned from the OFX address, together with the credentials you need to logon:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Online%20Banking3.png)

If this looks right you can enter your online banking user id and password for that bank.  Included are instructions from the financial institution on how to enroll in online services in case you have not done that yet.

It is possible that your bank will also challenge you to provide more information as part of their "**Multi-Factor Authentication** ", or "AUTHTOKEN", or "ChangePassword" protocols - see   [OFX Security](OFX%20Security&ection-id={34AD5074-F79D-4ED9-A4FE-E1BC6B2761EA}&age-id={F16CFC57-A461-4E8F-8450-F9C71E6CF679}&nd&ase-path=https://d.docs.live.net/8be02e1f61cabe84/Money%20Specs/Documentation.one) for more information.

If you enter the right authentication information then you should see your online accounts which you can then **Add**  (if they are not already found in your list of accounts).

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Online%20Banking4.png)

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Online%20Banking5.png)
The blue question mark means the account numbers didn't match any of your existing accounts.  Click this question mark button to add this account to your list of accounts.  

If the account was found in your local database you will see a green check mark instead:
![](https://github.com/clovett/MyMoney.Net/wiki/Images/Online%20Banking6.png)

If you were expecting a green check mark, but instead see a blue question mark for a given account, then it means your account numbers don't match what was downloaded from your bank. You can go back to your Account Properties to fix your account number, then try again.  Sometimes a financial institution might add or remove a dash in the account number.   See [Setup Accounts](https://github.com/clovett/MyMoney.Net/wiki/Setup Accounts)

### Multiple Accounts at the same Financial Institution
If you are tracking multiple accounts in the same Money Database that come from the same online bank (for example, you may have a personal AMEX card and one for work) then you may need two separate online accounts for that bank, with different logon credentials.  

To set this up, edit the "Name" field of the OnlineAccount dialog so it is unique:
![](https://github.com/clovett/MyMoney.Net/wiki/Images/Online%20Banking7.png)

When you click Connect you will then be prompted for new credentials, type in the different credentials.  

**Deselecting Accounts** 
Sometimes (for example, when the accounts are linked at the financial institution) the online bank will return both accounts again when you login with the new credentials and so you will see two green checkmarks like this:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Online%20Banking8.png)

But you may not want to do this.  If you used your work credentials, you may want to de-select your personal AMEX card by clicking the green checkmark.  You will then see this :

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Online%20Banking9.png)

This will ensure that it doesn’t get confused and try and download your personal AMEX info using your work AMEX credentials.

### Downloading Statements

Now when you click the download button the following tab appears at the bottom section of the app:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Online%20Banking10.png)
And when complete it tells you how many transactions were downloaded:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Online%20Banking11.png)

You can click the row titled "Downloaded 43 new transactions" to see just those transactions that were downloaded.  From there you can add missing [Category](https://github.com/clovett/MyMoney.Net/wiki/Categories) information.  They will stay **bold**  as a reminder that you need to review them .  A good practice is to only accept the ones you have receipts for.  For example, I recently found a transaction for several thousand dollars for the purchase of a painting in Denmark on my credit card.  I had no recollection of this transaction, nor any receipt, and was able to quickly inform my credit card company and start the fraud investigation the same day the charge appeared in my downloaded transactions.  The bold highlighting helps make these new 'unverified' transactions more visible.

The first download will get as much data as is available from the online service.  If you need more history you may be able to manually download OFX, QFX or QIF files from your bank's website and then use File/Import… to import those in the money program.    You can also import OFX, QFX or QIF files from other financial software packages if you have the history there.  The **OFX or QFX format**  is preferred, QIF is harder to merge because it doesn't contain account information.  

Sometimes the OFX service might be down for maintenance, and you will get an error like this:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Online%20Banking12.png)
When this happens you can click the "Details" link to find out more about what happened, sometimes this contains a message from the bank as to why the service is unavailable.   If this keeps happening, you can use the X button to remove the online account and stop trying.  You can manually remove the online connection by clearing the Online Account field in your Account Properties dialog.

### Download Range
By default for new accounts the program requests the last 30 days.  After the first download it requests new transactions from the last time you clicked "Download".  But if you need to you can reset the "**Last Download** " date using the Account Properties dialog.  See [Setup Accounts](https://github.com/clovett/MyMoney.Net/wiki/Setup Accounts).


See also: [Merging](https://github.com/clovett/MyMoney.Net/wiki/Merging) | [Home](https://github.com/clovett/MyMoney.Net/wiki/Home)






