# XS2A API

## Use Case Overview

The following section shows the use cases covered.

**My Accounts**
* Show my accounts

**Account Data**
* Show account data (balance) of one of my accounts

**Account Transactions**
* Show transactions of one of my accounts

## Use Case Category - My Accounts

![UC1](https://github.com/swissfintechinnovations/ca-payment/blob/b9642930221a1e5271c5e8adb47f78f432fe12eb/XS2A-UC1.png)

### Customer Core Use Cases

* Show my accounts

### TPP Functionality
* Return the list of all accounts accessible for the logged in user

* Retrieve a specific account with details

### FI API Paths

* /accounts/v[x]

(e.g. /accounts/v1 where v1 is the major version 1 of the API)

## Use Case Category - Account Data (balance)

![UC2](https://github.com/swissfintechinnovations/ca-payment/blob/b9642930221a1e5271c5e8adb47f78f432fe12eb/XS2A-UC2.png)

### Customer Core Use Cases

* Show account data (balance) of one of my accounts

### TPP Functionality

* Retrieve account data of a specific account

### FI API Paths

* /accounts/v[x]/{accountId}/balance

(e.g. /accounts/v1/5423/balance where v1 is the major version 1 of the API and 5423 the account ID)

## Use Case Category - Account Transactions

![UC3](https://github.com/swissfintechinnovations/ca-payment/blob/b9642930221a1e5271c5e8adb47f78f432fe12eb/XS2A-UC3.png)

### Customer Core Use Cases

* Show transactions of one of my accounts

### TPP Functionality

* Retrieve transactions (to and from) of a specific account

* Retrieve details of a specific transaction

### FI API Paths
* /accounts/v[x]/{accountId}/transactions

(e.g. /accounts/v1/5423/transactions where v1 is the major version 1 of the API and 5423 the account ID)

# Payment API

## Use Case Overview

The following section shows the basic use cases covered.

**Payment Submission**

* Submit payments

* Show submitted payments incl. status

* Delete submitted payments before execution

**Payment Statements**

* Show all entries booked to the account (e.g. balance information)

**Standing Orders**

* Submit standing orders

* Show submitted standing orders incl. status 

## Advanced Use Cases

Certainly, with additional TPP logic, advanced use cases are possible as:

* Customer initiates payment at merchant and authorizes it at bank

* Customer pays to another end customer (Peer-to-peer)

* Customer approves direct debit at bank