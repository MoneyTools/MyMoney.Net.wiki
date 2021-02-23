

Thursday, February 09, 2012
12:26 AM

[Home](https://github.com/clovett/MyMoney.Net/wiki/Home)

Entering new categories is easy, simply type in the category name you want.  For example, I might enter "Food:Groceries" for this QFC item:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Categories.png)

The colon (:) separator denotes a sub-category, so I'm saying I want "**Groceries** " to be a sub-category of the top level "**Food** " category.   You can define any top level categories and sub-categories that you want, you can even have sub-sub categories if you really need them.

The drop down is automatically filtered to show you matching categories and you can just type in any new category you want here and it will add a new category for you.  

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Categories1.png)


When you enter a new category that has not been seen before the following dialog will appear:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Categories2.png)

Most of these fields are optional, except the name and Type.  The Tax Category field is used by the [Tax Report](https://github.com/clovett/MyMoney.Net/wiki/Tax%20Report) and is important if you want to export tax information to Turbo Tax.

When you select the "CATEGORIES" panel on the left you will see all your categories in a Tree view where you can manage them (add, delete, rename, etc).

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Categories3.png)


When you select a category from this Categories Panel it will instantly show you all transactions that are assigned that category together with a chart of historical spending :

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Categories4.png)

You can also get to this view from any transaction using Right Click "View By Category".  Once you are in this view you can also select a transaction and get back to the account that transaction belongs in using "View By Account" or the back button.

The Categories Panel provides the following context menu items:

**Properties**  brings up the categories dialog for the selected category.

**Add New Category**  allows you to add a new top level or sub category which will then be inserted in the right place in the tree.

**Rename**  allows you to edit the category name, but won't let you specify an existing name here.  If you want to "merge" two categories use Drag/Drop - see below.

**Delete**  can only delete an unused category and will pop up the rename category dialog if you have transactions using this category so that you can redirect those transactions to some other category.

You can also Drag/Drop a category anywhere in this list to change it's parent category.

For information **Balance Budget**  - see [Budgets](Budgets&ection-id=%7B34AD5074-F79D-4ED9-A4FE-E1BC6B2761EA%7D&age-id=%7B2B2724A8-3917-452A-A0AB-5982BBDE57FF%7D&nd&ase-path=https://pro1fb.docs.live.net/8be02e1f61cabe84/Money%2520Specs/Documentation.one)


**Reorganizing using Drag/Drop** 
You can drag one category and drop it on another to merge or move a category in the hierarchy.  For example, I could move the category "Memberships" from Household to Education, by dragging it up to Education and dropping it.
![](https://github.com/clovett/MyMoney.Net/wiki/Images/Categories5.png)

When I do that  the following dialog appears:

![](https://github.com/clovett/MyMoney.Net/wiki/Images/Categories6.png)

If you click the big "Move" block on the left it will move the Category, and all the transactions that used that category will now show "Education:Memberships" instead of "Household:Memberships".  

If you click "Merge" it will re-categorize all the transactions (or splits) that used to say "Household:Memberships" so they will all say "Household" instead.  So in a way "Merge" is like a delete operation for the category, but instead of leaving the transactions uncategorized, it moves them all to the new category you chose.


See also [Auto Categorization](https://github.com/clovett/MyMoney.Net/wiki/Auto%20Categorization) | [Home](https://github.com/clovett/MyMoney.Net/wiki/Home)





Created with OneNote.

