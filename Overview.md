# Structure of the APIs
The APIs offered are structured into blocks as shown in the following figure. These blocks are developed independently and can also be implemented individually.

![API Structure](https://github.com/swissfintechinnovations/ca-payment/blob/bcec609295eabb0664c7db291e4fce4ee93ee79e/XS2A.and.Payment-API.png)
## XS2A API
With the Access-to-Account API, read only operations on the given account can be performed.

## Payment API
The Payment API, payment submission as well as payment initiation services can be addressed.

# Payment Types (aligned with SIX)
The payment types defined in the [Swiss Business Rules](https://www.six-group.com/dam/download/banking-services/interbank-clearing/de/standardization/iso/swiss-recommendations/archives/business-rules/business-rules.pdf) are considered for this API. For the message regarding the payment initiation submission and the request of account transaction, the payment types are categorized as follows.

## IBAN payments
Collection for IBAN payments with following characteristics:

* Contains a valid Swiss creditor and Swiss debtor IBAN (CH or LI), currency CHF or EUR.

* Contains a valid Swiss creditor and Swiss debtor IBAN (CH or LI), currency is not CHF or EUR.

* Contains a valid SEPA-country creditor and Swiss debtor IBAN (CH or LI), currency is EUR.

* Contains a foreign non SEPA-country creditor and Swiss debtor IBAN (CH or LI), contains a creditor agent, all currencies allowed.

## ISR payments

Contains a vali* d Swiss debtor IBAN (CH or LI) an ISR-participant number, creditor agent is empty, ISR-reference is delivered, currency is CHF or EU.

## Other payments

Collection for all*  other payments with following characteristics:

Contains a domestic or foreign creditor bank account, Swiss debtor IBAN (CH or LI), contains a creditor agent, all currencies allowed.

## Overview of Payment Types
The overview of the payment types as defined by _Swiss Payment Standards_ can be found [here](https://www.six-group.com/de/products-services/banking-services/payment-standardization/standards/iso-20022.html) (SPS)