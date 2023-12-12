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

## Use Case Category - Payment Submission

![UC1P](https://github.com/swissfintechinnovations/ca-payment/blob/c7672deab83a706274d9a3efe52d59f4a472a518/Payments-UC1.png)

### Customer Core Use Cases

* Submit payments

* Show submitted payments incl. status

* Delete submitted payments (before execution)

* Show all initated payments

### TPP Functionality

* Submit ISO20022 XML payment instruction (PAIN.001)

* Retrieve a specific submitted PAIN.001 message

* Get status report (PAIN.002) for a specific payment instruction

* Delete a submitted ISO20022 XML PAIN.001 message before execution

* Initiate new payments submission

* Retrieve a specific payment submission

* Retrieve a specific payment submission’s status

* Delete a submitted payment message before execution

* Return the list of all initated payments of all types

### FI API Paths

* /iso20022/v[x]/payments

* /payments/v[x]

* /single-payments/v[x]

(e.g. /iso20022/v1/payments where v1 is the major version 1 of the API)

## Use Case Category - Statements

![UC2P](https://github.com/swissfintechinnovations/ca-payment/blob/c7672deab83a706274d9a3efe52d59f4a472a518/Payments-UC2.png)

### Customer Core Use Cases

* Show all entries booked to the account (e.g. balance information)

### TPP Functionality

* Get list of resource links to account statements (CAMT.053)

* Retrieve a specific CAMT.053 document

### FI API Paths

* /iso20022/v[x]/statements

(e.g. /iso20022/v1/statements where v1 is the major version 1 of the API)

## Use Case Category - Standing Orders

![UC3P](https://github.com/swissfintechinnovations/ca-payment/blob/c7672deab83a706274d9a3efe52d59f4a472a518/Payments-UC3.png)

### Customer Core Use Cases

* Submit and manage standing orders

### TPP Functionality

* Create a new Standing Order

* Delete a specific standing order submission

* Retrieve a specific standing order submittsion

* Retrieve a specific standing order submission’s status

### FI API Paths

* /standing-orders/v[x]

(e.g. /standing-orders/v1 where v1 is the major version 1 of the API)

## Advanced Use Cases

Certainly, with additional TPP logic, advanced use cases are possible as:

* Customer initiates payment at merchant and authorizes it at bank

* Customer pays to another end customer (Peer-to-peer)

* Customer approves direct debit at bank