# Software Requirement Specification for Automated Teller Machine
**Prepared by**
* Pranta Biswas - 18511038 
* Taima Rahman Mim - 18511051
* Sabrina Subah Nisa - 18511043
* Lamia Habib - 18511014
* Jannatul Ferdous Esha - 18511012
* MD. Mehedi Hasan Ridoy - 18511022 


**Bangladesh University of Professionals** \
**Software Testing and Maintenance (ICE-4205)** \
**06 September 2021**

# Chapter 1
## 1. Introduction
This Software Requirements Specification (SRS) is intended for users, managers, developers of the Automated Teller Machine (ATM) OPERATIONAL SOFTWARE and those evaluating its potential use. An automated teller machine (ATM) is a computerized telecommunications system that provides consumers a secure means of conducting financial transactions, in a public space without the need for a human bank teller. Through ATM, customers interact with a user-friendly interface that enables them to access their bank accounts and perform various transactions. 

### 1.1 Purpose
This document explains the software requirements and specification (SRS) of an automated teller machine (ATM). This document is intended for both client and developer (designer, testers and maintainers). The reader is assumed to have a basic knowledge of banking accounts and accounts services. Knowledge and understanding of unified modeling languages (UML) diagrams is also required.

This SRS describes External Interface, Performance and Software System Attributes requirements of ATM version1.0. This document is intended for the following group of people-
* Developers for the purpose of maintenance and new releases of the software
* Management of the bank
* Documentation writers
* Testers

### 1.2 Document Conventions
* PIN (Personal identification number): Is a numeric password shared between a user and a system that can be used to authenticate the user to the system.
* Account: A single account at a bank against which a transaction can be applied. A customer can only hold one account.
* ATM (Automated Teller machine): An electronic telecommunications device that enables the customers of a financial institution to perform financial transactions without the need for a human cashier, clerk or bank teller.

### 1.3 Intended Audience
The intended audience for this SRS consists of: 
* Software engineers
* System engineers
* System customers
* System test engineers
* System customers
* System maintenance engineers
* Managers

### 1.4 Additional Information
This document references to Automated Teller Machine software ATM version1.0. This software makes it easy for the user to execute various transactions in his account without going to bank. ATM software makes it extremely easy to conduct transactions and convenient in terms of time and simplicity. This software delivers incentives such cash withdrawals, balance transfers, deposits, inquiries, credit card advances and other banking related operations for customers. It also allows the administrator to fix the tariffs and rules as and when required.

# Chapter 2
## 2. Overall Description
### 2.1 Product Perspective
* The ATM is a single functional unit consisting of various subcomponents.
* The ATM network system doesn't work independently. It has to work together with the computer software owned by banks. So this software allows the user to access their bank accounts through an ATM which can updates, configures and accesses the details and data of the user from his/her database without any aid of human bank teller.
* This software accommodates an operator who can load money in the ATM machine, validate deposits made by a customer, and make sure the system hardware is always on and on power.
* In this software there used some hardware components which are cassettes, memory, drives, dispensers i.e. for receipts and cash, a card reader, printer, switches, a console, a telephone dialer port, a networking port and disks.
* The ATM system communicates with the bank’s central server.

### 2.2 Product Functions
The major functions that ATM performs are described as follows:-
1. Login: First the user have to login his account giving the account number and password.
2. Language Selection: After the user has logged in, the display provides him with a list of languages from which he can select any one in order to interact with the machine. In the first time uses the user is prompted with an option that whether he wants the selected language to be fixed for future use so that he is not offered with the language selection menu in future thus making the transaction a bit faster. But in future if the user want to change the language they has the freedom. 
3. Account Maintenance: The various functions that a user can perform with his account are as follows:-Account Type:-
 * Account Type:The user has the freedom to select his account type to which all the transactions are made, i.e. he can select whether the account is current account or savings account etc.
 * Withdrawal/Deposit: The software allows the user to select the kind of operation to be performed i.e. whether he wants to withdraw or deposit the money.
 * Amount: The amount to be withdrawn or deposited is then mentioned by the user.
 * Denominations: The user is also provided with the facility to mention the required denominations. Once he enters his requirements the machine goes through its calculations on the basis of current resources to check whether it is possible or not. If yes, the amount is given to the user otherwise other possible alternatives are displayed.
 * Money Deposition: Money deposition shall be done with an envelope. After typing the amount to be deposited and verification of the same, the customer must insert the envelope in the depositary.
 * Balance Transfer: Balance transfer shall be facilitated between any two accounts linked to the card for example saving and checking account.
 * Balance Enquiry: Balance enquiry for any account linked to the card shall be facilitated. The user can check the balance before and after withdrawal or deposit the money.
4. Billing:- After any transaction occurred that will be recorded in a form of a receipt. The user is prompted with an option whether he wants the printed statement of the transaction or just the updating in his account. And if the user want, the printed receipt will give after dispenses cash. 
5. Cancelling:- The customer shall abort a transaction with the press of a Cancel key. For example on entering a wrong depositing amount. In addition the user can also cancel the entire session by pressing the abort key and can start a fresh session all over again.
6. Map locating other machines:- The machine also has a facility of displaying the map that marks the locations of other ATM machines of the same bank in the entire city.

### 2.3 User Classes and Characteristics
There are several users of the ATM network:
1. Customers: Customers are simply members of the general public with no special training. There are two types of customer.
* Novice customer: This uses has a little or no experience with electronic means of account management. As he is not a frequent user, he will manage the system easily if the system supported in every possible way. In this software the user can easily interact with the mechanism at every step of the transaction, both with the help of visual and audio help session.
* Experienced customer: This user has used an ATM on several occasions before and does most of his account management through the ATM. There is only a little help session that too at the beginning of the session thus making the transaction procedure faster.
2. Bank security personnel: He need have no special education or experience.
3. Maintainers: He must be experienced network administrators. The maintainer should be the only person that is allowed to connect anew ATM to the network. This user is familiar with the functioning of the ATM. This user is in charge of storing cash into the ATM vault and repairing the ATM in case of malfunction. This user is presented with a different display when he logs in with the administrator’s password and is provided with options different from that of normal user.

### 2.4 Operating Environment
The hardware, software and technology maintained following operating environment:
* Continuous power supply
* Ability to read values from a keyboard 
* Ability to count the currency notes 
* Ability to connect to bank’s network 
* Ability to validate user 
* Ability to give printed receipt 

### 2.5 User Environment
| Particulars | Client System | Server System |  
| --- | | --- | | --- | 
| Operating system | Windows2000prof/Linux | Linux |
| Processor | Pentium 4, 1.2GHz | Pentium 4, 2GHz |
| Hard Disk | 40GB | 100GB |
| RAM | 256GB | 512GB |

### 2.6 Design and Implementation Constraints 
The major constraints that the project has are as follows:-
1. The ATM must service at most one person at a time.
2. login 
* validate account number 
* validate if the account number is hosted bank, if not prompt an error message 
* validate if the account number is functional, if not prompt an error message 
* validate PIN 
* validate that PIN is not blank, if blank prompt error message “Please enter PIN” 
* validate that PIN matches with the account number, if not prompt error message 
“Incorrect PIN, please try again” 
3.The number of invalid pin entries attempted must not exceed three. After three unsuccessful login attempts, the card is seized/blocked and need to be unlocked by the bank.
4. The simultaneous access to an account through both, the ATM and the bank is not supported.
5. The minimum amount of money a user can withdraw is Rs 100/- and the maximum amount of money a user can withdraw in a session is Rs.10,000/- and the maximum amount he can withdraw in a day is Rs 20,000/-
6. Before the transaction is carried out, a check is performed by the machine to ensure that a minimum amount of Rs 1000/- is left in the user’s account after the withdrawal failing which the withdrawal is denied. 
7. The minimum amount a user can deposit is Rs 100/- and the maximum amount he can deposit is Rs 10,000/-.
8. A user can select only that cellular operator for mobile bill clearings that is supported by the bank.
9. The software requires a minimum memory of 20GB.
10. The database used should be Oracle7.0.
11. There shall be a printer installed with the machine to provide the user with the printed statement of the transaction.
12. For voice interactions, speakers should also be there to accompany the machine.












