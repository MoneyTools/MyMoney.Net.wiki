



    Thursday, February 09, 2012

    3:25 AM



[Home](https://github.com/clovett/MyMoney.Net/wiki/Home)



**Warning:** The budget feature is still very much a work in
progress.  All suggestions are welcome.



Budgeting is about
"managing" your money in a proactive way.  Rather than passively spending your money on
things that come along, budgeting helps you invest your money in the things
that are important to you, and control the spending on things that are not
important.  You may have experienced the
fact that money likes to get itself spent on something, whether you like it or
not.  The Budgeting features below are
designed to help you make a plan then implement it and then see how you are
doing along the way.



The first step in
building a budget is deciding which bank accounts to include.  You can add a bank account by checking the
following box on the [Account
Properties](https://github.com/clovett/MyMoney.Net/wiki/Setup Accounts) dialog:



![](    https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets.png)



The budget then
operates on your top level categories over transactions in these accounts.  Why would you exclude an account from the
budget you might ask?  Well depends on
what your goals are.  If your goal is to
manage day to day spending then a long term investment account might not be
relevant to that goal.  If you have
accounts for your children or a petty cash account that you don't want to
bother tracking spending  in because it
is just small potatoes, then those might be excluded from your budget.  



The budget then will
be managed primarily from the [Categories](https://github.com/clovett/MyMoney.Net/wiki/Categories)
panel.  Initially you will see a column
of zeros in the where the budget balances will be:



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets1.png)



The first thing to
do in setting up a budget is to look at past spending trends to get an idea of
how much you need to allocate for each top level category.  When you select a category it shows the
"History"  of that category as
a graph, for example "Clothing" might look like this:



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets2.png)



If you don't have
this much history yet, then you can change the Year drop down to
"Month".  It is good if you can
import at least one year's worth of data from your previous financial software
because many categories are cyclical in nature and so you will not get an
accurate picture until you have recorded a year.  For example, heating goes up in winter while
water usage goes up in summer.  Similarly
if you celebrate Christmas then December tends to be a special month, so unless
you have recorded a previous December it will be hard to budget for it and so
on.



Then from this graph
you can see the projected trend predicts you will spend $2817 in 2012. So you
can divide this by 12 and use it as your monthly budget.    You can then right click the category and
bring up the "Properties" dialog, and there you can enter this budget
amount.  

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets3.png)



The **Actual** field here is showing the average
monthly spending.  This field is just
here for your convenience, you can ignore it or you can compute the actual
spending for different ranges of time using the following drop down combo:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets4.png)



Once you have setup
the category budget amounts for all categories you want to include in your
budget you can then start to balance your budget using the "Balance
budget…" category panel context menu item :

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets5.png)

When you select this
command the following additional UI appears in the categories panel:



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets6.png)



If you want to start
budgeting without any concern with past history then enter the date of the last
full month.  If you have not finished a
month yet, then wait until the month is finished before "balancing"
the budget - just like you wait for a statement before balancing a bank
account.  You can also go back in time as
far as you want, for example back to the beginning of the year if you want the
year to be balanced.  But once you start
balancing you cannot go backwards from there, you can only go forwards.



After you select a
start date press the "Start" button.    If you have transactions that are missing
category information then then the "Start" button will auto-cancel
and you will see this error message. 
When you click OK it will show you which transactions are missing the
information that is needed:



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets7.png)



If it shows you a
"Split" transaction then the category information is missing from the
split, or the split is not complete:



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets8.png)



For example, when
you expand this split you might see there is an **unassigned
amount** listed:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets9.png)



Transfers may be
flagged also if the transfer is from a "budgeted" account to a
"non-budgeted" account. This means the money has left the realm of
the budget and therefore must be accounted for by categorization.  



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets10.png)



In this case just
add a category and try again.



Once all
transactions have the required category information the Start button will work
as follows.  First money is taken from
your **Income** category, typically
"savings" and is spread across your expense categories according to
the budget amounts you defined earlier. 
Then the actual expenses are subtracted for the month you specified and
the "balance" of your budget for that month is now showing.   You might see something like this:



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets11.png)



The categories that
show red have overspent their budgeted amount for that month.   This is normal.  Budgets do go over and under from month to
month and you will see this illustrated in the Budget chart which you can
display by clicking the Budget tab in the [Charts](https://github.com/clovett/MyMoney.Net/wiki/Charts)
area.

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets12.png)



But if you see
something unexpected you can click on that column to see the transactions for
that month.  You can also filter the
transaction view to show only the transactions included in your budget by
selecting the "**Budgeted**" filter
in the following dropdown above the main transaction register.

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets13.png)



While balancing your
budget, transactions included in your budget will have a check mark in the
status column as follows which means this transaction was included in your
budget.

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets14.png)

![](    https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets15.png)     Side Note: this transaction is "gray" because it represents a single line item of a split. You can use "go to related transaction" (F12) to see the real transaction that contains this split.



You can remove any
individual transaction from the budget by simply clearing this checkmark.  This is handy for unusual transactions that
are outside the scope of your budget.  For
example, it could be an unbudgeted item passing through your account, or
something so rare you don't want to bother "budgeting" it.



Another reason for
"removing" a transaction like this might be that the transaction
logically belongs to a previous month. 
For example, you might start your budgeting in January, but on Jan 2nd
this $844 deposit obviously has something to do with Christmas the previous
month which is before you started your budget, therefore you can weed out this
transaction from messing up our budget by simply clearing the check box.  This makes it possible to start a budget
anytime you want.



Another thing you
can do with this idea is include a future transaction in this month's
budget.  For example suppose you buy an
expensive piece of electronics on the 31st of the month and you find it is
defective and return it on the 3rd of the next month for a refund to your
account.  Well this would normally create
a spike in your budget graph and a weird profit in the next month's
category.   Instead of having this
meaningless noise in your budget you can just set the "IsBudgeted"
checkbox for the transaction on the 3rd of the next month so that transaction
effectively gets pulled into your current budget balance so it effectively
disappears completely.



**Budget Transfers**

Now in real life we
don't normally spend exactly according to our past spending habits every
month.  Some things go up and down over
time.  While it's true that you do need
to save up for big ticket items like property taxes or house repairs, school
fees or even that shiny new car, other types of categories are typically more
fungible.  In the example below I can see
that I didn't give away as much money as I had planned in my "Gifts"
category, so I have $131 left in that budget, but I can also see I over spent
on Food.  



Now, instead of
having to go back and tweak my category Budget amounts to deal with this minor
variation, I can instead do a one time transfer of money from one budget to
another by dragging the amount shown in the Gifts column and dropping it on the
Food column, like this:



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets16.png)



And when you do this
a category transfer dialog appears like this:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets17.png)



And you can enter
the amount of the transfer.  I might
decide to transfer $50 this time and now the balances will all be in the black
like this:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets18.png)



This way I don’t
need to carry forward the Food deficit and starve next month.  Instead by doing a transfer I am able to fine
tune my budget based on unforeseen variations that happen from month to month.  I can try harder to keep to my budget next
month and I can also remember to give more gifts, but budget transfers make the
system generally less rigid and more forgiving which in a way is also more
realistic.  Forgiveness like this is what
makes a budget actually work long term. 
Piling up fake debts to some rigid budget numbers is what kills most
budgeting systems.  The budget is just a
"tool", and it should be there to serve you, not punish you.



![](    https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets15.png)     NOTE: you can only do category transfers when in "Balance budget…" mode.          After clicking "Finish" you drag/dropping the category amounts will no longer create a category transfer.



This one time
transfer is actually recorded as a real transaction, but you will only see
these transactions when you are "viewing by category".  In this case you will see the following
transfer:



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets19.png)



Notice the "**Transfer to**:" mentions a category name,
and not a bank account.  This is a
"category transfer", or a "budget transfer" if you
like.  You can just delete this transaction
if you change your mind, or you can change the amount here and the budget
balances will be updated accordingly.



In fact, this is
what the "**Start**" button is
doing.  It is setting up a bunch of
automatic transfers from your Savings to the various budgeted categories.   If you click on your Savings  category you will see a whole bunch of
transfers like this where the amounts match what you entered in each category
Budget field:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets20.png)

This means you can
also do a one time tweak on the amount transferred from savings by editing the
amounts shown here.    You could also
transfer money from an expense category back to Savings if you find a surplus
building up there that you don't need to keep in that category.



Only when you find
yourself doing many similar category transfers every month do you need to then
go back and change the actual budgeted amounts in the Category Properties
dialog.



**Results Over Time**

Over time the Budget
tab will show your progress comparing the budget amount against actual
spending.   The green line on this graph
shows a linear regression of my expenses, which is in this case is above the
blue budget amount.   So in this case I
can clearly see that I am missing my budget goal.  So now I can make some decisions, either
tighten up spending, or increase my budget next year.  Perhaps one car is getting old and costing
more in repairs.  Maybe I need to sell a
car or slow down and get less speeding tickets :-)  Only I can really know the right thing to do
with this information.  

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets21.png)



**Next Month's Projection**

It is nice to also
be able to see where you are at on the current month before you actually
"commit" that budget by balancing. 
The Budget Chart will not only show the "projected"
expenditure on the green line, but it will also show the actual spending for
the current month .  The lighter
coloration of these columns is a reminder that this column is not officially
"balanced" yet, so the final numbers of "03/2012" could end
up being different once all the transactions are finalized and I'm done
removing noise and balancing with category transfers and so on.



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets22.png)



In this case I can
see I'm already over budget on this category, so this is a reminder to tighten
the belt on that category until the end of the month.     

![](    https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets15.png)     Note: The running average line in green does NOT take the last column into account as early on in the month this would be misleading.

     

**The Big Picture**

Finally, once you
have all this working you can also click the "Budget" graph tab when
you are not looking at a specific Category from the Categories Panel and the
chart shows you the "**Total Budget**",
which is an all up summary across all categories.  You can also run the "**Budget**" report to get a table showing all
the numbers across all categories with highlighting in red for those that went
over budget and totals for each month at the bottom.



![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets23.png)





**Starting Over**

You can reset all
your budget balancing using the "**Reset
Budget**" command on the Categories Panel context menu.  This will also remove all category
transfers.  This is not an undoable action.  So
if you change your mind then don't "Save" when you exit.

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Budgets24.png)



[Home](https://github.com/clovett/MyMoney.Net/wiki/Home)













