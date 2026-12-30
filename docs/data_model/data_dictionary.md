# Retail banking data dictionary

## Accounts

| column name | description | type | nullable | key/reference | unique |
| --- | --- | --- | --- | --- | --- |
| id | Internal identifier for the account | varchar | no | pk | yes |
| account_number | Account number assigned by the bank | varchar | no |  | yes |
| balance | Balance recorded for the account | number | no |  | no |
| branch_id | Identifier of the branch associated with the account | varchar | no | fk | no |
| customer_id | Identifier of the customer who owns the account | varchar | no | fk | no |
| opened_date | Date the account was opened | date | no |  | no |
| status | Account status | varchar | no |  | no |
| type | Category of bank account | varchar | no |  | no |

## Branch_Addresses

| column name | description | type | nullable | key/reference | unique |
| --- | --- | --- | --- | --- | --- |
| id | Identifier for the address record | varchar | no |  | yes |
| branch_id | Identifier of the branch at this address | varchar | no | pk | yes |
| city | City or town where the branch is located | varchar | no |  | no |
| country | Country where the branch is located | varchar | no |  | no |
| postal_code | Postal code for the branch address | varchar | no |  | yes |
| state | State, province or region recorded for the address | varchar | no |  | no |
| street | Street address of the branch | varchar | no |  | no |

## Branch

| column name | description | type | nullable | key/reference | unique |
| --- | --- | --- | --- | --- | --- |
| id | Internal identifier for the branch | varchar | no | pk | yes |
| email | Contact email address for the branch | varchar | no |  | yes |
| name | Name of the branch | varchar | no |  | yes |
| phone | Contact phone number for the branch | varchar | no |  | yes |
| routing_number | Banking routing identifier recorded for the branch | varchar | no |  | yes |

## Customer

| column name | description | type | nullable | key/reference | unique |
| --- | --- | --- | --- | --- | --- |
| id | Internal identifier for the customer | varchar | no | pk | yes |
| date_of_birth | Customer’s date of birth | varchar | no |  | no |
| email | Customer’s contact email address | varchar | no |  | yes |
| first_name | Customer’s given name | varchar | no |  | no |
| last_name | Customer’s family name | varchar | no |  | no |
| phone | Customer’s contact phone number | varchar | no |  | no |
| tax_identifier | Customer’s tax identification number | varchar | no |  | yes |

## Transactions

| column name | description | type | nullable | key/reference | unique |
| --- | --- | --- | --- | --- | --- |
| id | Internal identifier for the transaction | varchar | no | pk | yes |
| account_id | Identifier of the account the transaction belongs to | varchar | no | fk | no |
| amount | Monetary amount recorded for the transaction | number | no |  | no |
| description | Description supplied for the transaction | varchar | no |  | no |
| timestamp | Date and time recorded for the transaction | timestamp | no |  | no |
| type | Transaction category recorded in the source | varchar | no |  | no |
