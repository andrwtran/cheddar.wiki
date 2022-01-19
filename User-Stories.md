## Accounts

I can see a list of my accounts and can add, edit, or delete an account as needed.

Acceptance Criteria

* A list of current accounts in a sidebar.
* A button to add a new account in a sidebar.
* A button and input to edit an account in a sidebar.  
* A button to delete an account in a sidebar and a warning message before proceeding.
* Validation that account name is not an empty string or a duplicate.

## Transactions

I can see a list of recent transactions for the current month and can add, edit, or delete a transaction as needed.

Acceptance Criteria

* A button and input to add a transaction in a sidebar.
* A separate page with a table of all of user's transactions.
* Edits can be made to a transaction by typing in the appropriate field of the transactions table.
* A button on transactions page to delete a transaction.
* Validation that payee is not an empty string, that the amount is a right size number, and that the date is a proper date in the future. 

## Categories

I can add or remove preset categories to transactions to track category-specific spending.

Acceptance Criteria

* A list of transaction categories in a sidebar, each with a link to a table of transactions in that category.
* Edits can be made in any transactions table by selecting a different category from a drop down menu.
* A pie chart of the various categories of spending that month in the main panel. 
* Integrates with budgets feature for category-specific budgets.

## Budgets

I can add, edit, or delete monthly budgets that track my total or category-specific spending and show graphs of my progress.

Acceptance Criteria

* A button in the main panel to create a new budget with a pop-up form that walks the user through each field.
* A button in the main panel to edit a budget with a pop-up form to change the name, amount, or category.
* A button in the main panel to delete a budget.
* Validation that budget name is not null and budget amount is a right size number.
* A pie chart in the main panel of the progress of the total budget.
* A bar chart in the main panel for the progress of each category budget.
* A bar chart in the main panel of monthly spending for the last 6 months.
* A bar chart in the main panel of monthly earnings for the last 6 months.