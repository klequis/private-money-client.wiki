## Helpful VS Code addins/extensions (some are essential '\*')

- Auto Close Tag- Auto Rename Tag
- Bracket Pair Colorizer 2- ESLint\*
- One Dark Pro (nice theme)
- Prettier\*
- TODO Highlight
- Visual Studio IntelliCode

## Get a Data File

I'm currently working on file import functionality which will make it easy to add your initial data and periodic updates. Until this is done, here is what you need to do.

1. Pick one of your active checking or credit card accounts and download your data (year to date is a good start) in `csv` format.

2. Give the file a name like this: [acctNum last 4].[cc|chk].[bank name].[whatever you want].csv. 'cc' is credit-card & 'chk' is checking. For example `1234.cc.my-bank.joe-checking.csv`. The need to follow a naming convention is being removed from the program, but follow it for now.

3. Put the file in server/data

## Setup an Account

Creating a UI for account creation is the next task in line to be done. For now, you need to do this manually. I use MongoDB Compass edit data, but you can use any MongoDB editor.

> You only need to setup accounts for credit or checking accounts.

> Oops. If you followed the setup with demo data you should delete its account and data/csv file.

### Create a new document in MongoDB

1. Go to the `private-money` data base.
2. Open the data file in a spreadsheet to view it.
3. In the 'accounts' collection create a new document.

### Add fields to the document

#### Document structure

| fieldName            | dataType | Required | Note                                                          |
| -------------------- | -------- | -------- | ------------------------------------------------------------- |
| acctId               | String   | Yes      | Use the name of the `csv` file without the '.csv' extension.  |
| dataFileName         | String   | Yes      | The name of the `csv` file including extension. (No Path)     |
| hasHeaders           | Boolean  | Yes      | Does the file have headers (a.k.a column labels) true / false |
| hasCreditDebitFields | Boolean  | Yes      | See below                                                     |
| colMap               | Object   | Yes      | Its values are the properties that follow                     |
| colMap.date          | Int32    | Yes      | Column number for date                                        |
| colMap.description   | Int32    | Yes      | Column number for the transactions description                |
| colMap.debit         | Int32    | Yes      | Column number for debits                                      |
| colMap.credit        | Int32    | Yes      | Column number for credits                                     |
| colMap.type          | Int32    | No       | Column number for type colum if present                       |
| colMap.checkNumber   | Int32    | No       | Column number for check number if present                     |
| swapAmountFieldSign  | Boolean  | Yes      | See below                                                     |

#### Field Detail

Each combination of institution & account type (checking or savings) has differences that need to be recorded in the document fields for the account. Some of the fields you will need to add are obvious. Here are the rest:

**hasCreditDebitFields:** Your downloaded `csv` file may have a single 'amount' field or separate 'credit' & 'debit' fields. If the file has 'credit' & 'debit' fields, set this field to `true`. If it has a single 'amount' field, set this field to `false`.

**colMap:** `colMap` is a mapping from a column that Private Money expects/requires to the position of the column in you `csv` file. Not all financial institutions put the columns in the same order and they may have additional columns that Private Money does not make use of. You need to specify the column number for each field in `colMap`.

- The first column in the file is column number 1.
- Find the colmn that contains the date. If, for example, it is column 2, then `colMap.date` will have a value of 2.
- Do the same for each row in the below table.

> If your `csv` file has both a 'transaction date' & a 'post date', use the 'post date'

> If your `csv` file has a single 'amount' column, give both `colMap.credit` & `colMap.debit` the number for the 'amount' column.

**swapAmountFieldSign:** This field is a bit complicated.

In Private Money, an expense is money you spend and income is money you receive. Expenses are negative numbers and income are positive numbers. Your checking account likely follows this convention. I.e., credits are positive and debits are negative. However, not all credit cards do this. The `csv` file from your credit card may say

| description    | amount |
| -------------- | ------ |
| Gym membership | 25.00  |

Meaning the balance of you card went up and you owe more money. This is an expense and needs to be converted by Private Money to a negative number. To tell Private Money to do this, set `swapAmountFieldSign` to `true`. If not, set it to `false`.

_Example 1_

| description | debit | credit |
| ----------- | ----- | ------ |
| COSTCO      | 25.00 |        |
| Home Depot  | 30.00 |        |
| A&P Grocery | 50.00 |        |
| Home Depot  |       | -30.00 |

In rows 1 - 3 spent money at COSTCO, Home Depot & A&P Grocery. These are expenses and need to be negative. In row 4, you returned your Home Depot purchase (-30.00). This is money you received ('income') and it needs to be a positive number. In this case you will set `swapAmountFieldSign` to `true`.

_Example 2_

| description | amount |
| ----------- | ------ |
| COSTCO      | -25.00 |
| Home Depot  | -30.00 |
| A&P Grocery | -50.00 |
| Home Depot  | 30.00  |

The first 3 rows are expenses and their 'amounts' are negative. Row 4 is a refund, it is income and is positive. This is as Private Money expects so set `swapAmountFieldSign` to `false`.

## Import your data

There is no UI functionality for importing data. You need start the server and execute the following

```
http://localhost:3030/api/import
```
