Problem Statement
An Automated Teller Machine (ATM) is intended to replace the older version of banking system transaction, where the customers feel inconvenient with the existing transaction method as it was done by the hands of bank employees. Its true purpose is to provide convenient withdrawal service in everywhere even if customer does not come to a bank. The transaction here is done in person by the customer rather not employee thus makes the customer feel safe and secure. A software is to be designed that will control ATM having a magnetic stripe reader for reading ATM card. The bank provides computer to maintain its own account and process transaction against them through a localized or globalized server.
The ATM will serve one customer at a time. A customer will be required to insert an ATM card and enter personal identification number (PIN) – both of which will be sent to the bank server for validation as part of each transaction. The customer will then be able to perform one or multiple transaction. The card will be retained in machine until the transaction is done by the customer and can be availed after the end of transaction.
During each transaction ATM will communicate to the bank server where all the user data is located and obtain the verification that it was allowed by the bank. If the customer’s given PIN is not verified by bank, they will be required to re-enter the PIN again before a transaction can be proceeded. If the customers PIN cannot be verified 3 times, the card will be permanently retained by the machine and customer will have to contact the bank to get it back. If the reason for failed transaction is other than invalid PIN, the ATM will display an explanation of the problem.
The ATM will also store an internal log of transactions done by itself so any further ambiguities can be resolved which can be caused by hardware failure in the middle of a transaction. Each entry will be made in the log when ATM is started up and shut down, for each message sent to the Bank (along with the response back, if one is expected), for the dispensing of cash, and for the receiving of an envelope. Log entries may contain card numbers and amounts, but for security will never contain a PIN.
Also availing ATM facility will also be present in the software system. A customer is required to open/have an account in the bank and apply for the ATM card. The bank also provides SMS updates for every transaction of customer’s account. To obtain SMS updates, customer is required to register his/her mobile number against his account in the bank.
The software will also have to consider special cases like ATM without any cash, electricity failure, faulty dispenser, worn out card reader, broken keypad, receipt malfunctions, software glitches. So, the system will have to give report of these cases to bank so it can be manually fixed later, or system can be put onto standby mode. A regular basis maintenance can be scheduled to check the status of the system.
 
Software Requirement Specification
1. Introduction
This Software Requirements Specification (SRS) is intended for users, managers, developers of the Automated Teller Machine (ATM) OPERATIONAL SOFTWARE and those evaluating its potential use. An automated teller machine (ATM) is a computerized telecommunications system that provides consumers a secure means of conducting financial transactions, in a public space without the need for a human bank teller. Through ATM, customers interact with a user-friendly interface that enables them to access their bank accounts and perform various transactions.
1.1 Purpose:
This document explains the software requirements and specification (SRS) of an automated teller machine (ATM). This document is intended for both client and developer (designer, testers and maintainers). The reader is assumed to have a basic knowledge of banking accounts and accounts services. Knowledge and understanding of unified modeling languages (UML) diagrams is also required.
This SRS describes External Interface, Performance and Software System Attributes requirements of ATM version1.0. This document is intended for the following group of people:-
•	Developers for the purpose of maintenance and new releases of the software. 
•	Management of the bank. 
•	Documentation writers. 
•	Testers.
1.2 Document conventions:
• PIN (Personal identification number): Is a numeric password shared between a user and a system that can be used to authenticate the user to the system.
 • Account: A single account at a bank against which a transaction can be applied. A customer can only hold one account.
 • ATM (Automated Teller machine): An electronic telecommunications device that enables the customers of a financial institution to perform financial transactions without the need for a human cashier, clerk or bank teller.
1.3 Intended audience:
The intended audience for this SRS consists of: 
• Software engineers
 • System engineers
 • System customers
 • System test engineers
 • System customers
 • System maintenance engineers
 • Managers
1.4 Additional information: 
This document references to Automated Teller Machine software ATM version1.0. This software makes it easy for the user to execute various transactions in his account without going to bank. ATM software makes it extremely easy to conduct transactions and convenient in terms of time and simplicity. This software delivers incentives such cash withdrawals, balance transfers, deposits, inquiries, credit card advances and other banking related operations for customers. It also allows the administrator to fix the tariffs and rules as and when required.
1.5 Contact information/SRS team members:
Team Members:
i.	Jannatul Ferdous Esha- 18511012
Emai-Jannatul.ferdous.esha11235@gmail.com
ii.	Lamia Habib-18511014
Email-lamiahabib0123@gmail.com
iii.	Mehedi Hasan Ridoy-18511022
Email-mehedihassanrid@gmail.com
iv.	Pranta Biswas (Team Leader)-18511038
Email-prantabiswas333@gmail.com
v.	Sabrina Subah Nisa-18511043
Email-sabrina.nisa43@gmail.com
vi.	Taima Rahman-18511051
Email-taimarh@gmail.com
1.6 References:
The references for the above software are as follows:-
[1] Software engineering / Ian Sommerville. — 9th ed.
[2] Requirements Engineering: Processes and Techniques’ by G. Kotonya and I. Sommerville, John Wiley & Sons, 1998 www.scribd.com/doc/11934168/srs-of-atm#scribd
[3] www.google.co.in 
[4] www.wikipedia.com
[5] IEEE. Software Requirements Specification Std. 830-1993.
[6] Chevy Chase Bank, UMBC Branch.
[7] Russell C. Bjork Requirements Statement for Example ATM System. Online. URL: http://www.maths-cs.gordon.edu/local/courses/cs211/ATMExample/
2. Overall Description
2.1 Product Perspective
	The ATM is a single functional unit consisting of various subcomponents.
	The ATM network system doesn't work independently. It has to work together with the computer software owned by banks. So this software allows the user to access their bank accounts through an ATM which can updates, configures and accesses the details and data of the user from his/her database without any aid of human bank teller.
	This software accommodates an operator who can load money in the ATM machine, validate deposits made by a customer, and make sure the system hardware is always on and on power.
	In this software there used some hardware components which are cassettes, memory, drives, dispensers i.e. for receipts and cash, a card reader, printer, switches, a console, a telephone dialer port, a networking port and disks.
	The ATM system communicates with the bank’s central server.
2.2 Product Functions
The major functions that ATM performs are described as follows:-
i.	Login: First the user have to login his account giving the account number and password.
ii.	Language Selection: After the user has logged in, the display provides him with a list of languages from which he can select any one in order to interact with the machine. In the first time uses the user is prompted with an option that whether he wants the selected language to be fixed for future use so that he is not offered with the language selection menu in future thus making the transaction a bit faster. But in future if the user want to change the language they has the freedom. 
iii.	Account Maintenance: The various functions that a user can perform with his account are as follows:-Account Type:-
•	Account Type:The user has the freedom to select his account type to which all the transactions are made, i.e. he can select whether the account is current account or savings account etc.
•	Withdrawal/Deposit: The software allows the user to select the kind of operation to be performed i.e. whether he wants to withdraw or deposit the money.
•	Amount: The amount to be withdrawn or deposited is then mentioned by the user.
•	Denominations: The user is also provided with the facility to mention the required denominations. Once he enters his requirements the machine goes through its calculations on the basis of current resources to check whether it is possible or not. If yes, the amount is given to the user otherwise other possible alternatives are displayed.
•	Money Deposition: Money deposition shall be done with an envelope. After typing the amount to be deposited and verification of the same, the customer must insert the envelope in the depositary.
•	Balance Transfer: Balance transfer shall be facilitated between any two accounts linked to the card for example saving and checking account.
•	Balance Enquiry: Balance enquiry for any account linked to the card shall be facilitated. The user can check the balance before and after withdrawal or deposit the money.
iv.	Billing:- After any transaction occurred that will be recorded in a form of a receipt. The user is prompted with an option whether he wants the printed statement of the transaction or just the updating in his account. And if the user want, the printed receipt will give after dispenses cash. 
v.	Cancelling:- The customer shall abort a transaction with the press of a Cancel key. For example on entering a wrong depositing amount. In addition the user can also cancel the entire session by pressing the abort key and can start a fresh session all over again.
vi.	Map locating other machines:- The machine also has a facility of displaying the map that marks the locations of other ATM machines of the same bank in the entire city.
2.3 User Classes and Characteristics
There are several users of the ATM network:
i.	Customers: Customers are simply members of the general public with no special training. There are two types of customer.
•	Novice customer: This uses has a little or no experience with electronic means of account management. As he is not a frequent user, he will manage the system easily if the system supported in every possible way. In this software the user can easily interact with the mechanism at every step of the transaction, both with the help of visual and audio help session.
•	Experienced customer: This user has used an ATM on several occasions before and does most of his account management through the ATM. There is only a little help session that too at the beginning of the session thus making the transaction procedure faster.
ii.	Bank security personnel: He need have no special education or experience.
iii.	Maintainers: He must be experienced network administrators. The maintainer should be the only person that is allowed to connect anew ATM to the network. This user is familiar with the functioning of the ATM. This user is in charge of storing cash into the ATM vault and repairing the ATM in case of malfunction. This user is presented with a different display when he logs in with the administrator’s password and is provided with options different from that of normal user.
2.4 Operating Environment
The hardware, software and technology maintained following operating environment:
•	Continuous power supply
•	Ability to read values from a keyboard 
•	Ability to count the currency notes 
•	Ability to connect to bank’s network 
•	Ability to validate user 
•	Ability to give printed receipt 
2.5 User Environment
Particulars	Client System	Server System
Operating system	Windows2000prof/Linux	Linux
Processor 	Pentium 4, 1.2GHz	Pentium 4, 2GHz
Hard disk	40GB	100GB
RAM	256GB	512GB

2.6 Design and Implementation Constraints 
The major constraints that the project has are as follows:-
i.	The ATM must service at most one person at a time.
ii.	login 
•	validate account number 
o	validate if the account number is hosted bank, if not prompt an error message 
o	validate if the account number is functional, if not prompt an error message 
•	validate PIN 
o	validate that PIN is not blank, if blank prompt error message “Please enter PIN” 
o	validate that PIN matches with the account number, if not prompt error message 
“Incorrect PIN, please try again” 
iii.	The number of invalid pin entries attempted must not exceed three. After three unsuccessful login attempts, the card is seized/blocked and need to be unlocked by the bank.
iv.	The simultaneous access to an account through both, the ATM and the bank is not supported.
v.	The minimum amount of money a user can withdraw is Rs 100/- and the maximum amount of money a user can withdraw in a session is Rs.10,000/- and the maximum amount he can withdraw in a day is Rs 20,000/-
vi.	Before the transaction is carried out, a check is performed by the machine to ensure that a minimum amount of Rs 1000/- is left in the user’s account after the withdrawal failing which the withdrawal is denied. 
vii.	The minimum amount a user can deposit is Rs 100/- and the maximum amount he can deposit is Rs 10,000/-.
viii.	A user can select only that cellular operator for mobile bill clearings that is supported by the bank.
ix.	The software requires a minimum memory of 20GB.
x.	The database used should be Oracle7.0.
xi.	There shall be a printer installed with the machine to provide the user with the printed statement of the transaction.
xii.	For voice interactions, speakers should also be there to accompany the machine.
2.7 Assumptions and Dependencies
The requirements stated in the SRS could be affected by the following factors:
•	One major dependency that the project might face is the changes when the bank policies changes regarding different services. That time the system needs to be updated with the same immediately. A delay in doing the same will result to tremendous loss to the bank.
•	Another constraint relating to the operating environment is that we are specific to Oracle Database.
•	The project could be largely affected if some amount is withdrawn from the user’s account from the bank at the same time when someone is accessing that account through the ATM machine. Such a condition shall be taken care of. 
3. External Interface Requirements:
3.1 User Interface Requirements: 
The interface provided to the user should be a very user-friendly one and it should provide an optional interactive help for each of the service listed. The user should experience the following sequence of events –
1.	A login screen is provided in the beginning for entering the required username/pin no. and account number. 
2.	An unsuccessful login leads to a reattempt (maximum three) screen for again entering the same information. The successful login leads to a screen displaying a list of supported languages from which a user can select anyone.
3.	In case of administrator, a screen will be shown having options to reboot system, shut down system, block system, disable any service.
4.	In case of reboot/ shut down, a screen is displayed to confirm the user’s will to reboot and also allow the user to take any backup if needed.
5.	In case of blocking system, a screen is provided asking for the card no. By entering the card no of a particular user, system access can be blocked for him.
6.	Administrator is also provided with a screen that enables him to block any service provided to the user by entering the name of the service or by selecting it from the list displayed.
7.	After the login, a screen with a number of options is then shown to the user. It contains all the options along with their brief description to enable the user to understand their functioning and select the proper option.
8.	A screen will be provided for user to check his account balance.
9.	A screen will be provided that displays the location of all other ATMs of same bank elsewhere in the city.
10.	A screen will be provided for the user to perform various transactions in his account.
The following reports will be generated after each session dealt with in the machine –
1.	The login time and logout time along with the user’s pin no and account number is registered in the bank’s database.
2.	The ATM’s branch ID through which the session is established is also noted down in the bank’s database.
3.	Various changes in the user’s account after the transactions, if any, arereported in the database.
4.	A printed statement is generated for the user displaying all the transactions he performed.
 
Other various user interface requirements that need to be fulfilled are as follows-
1.	The display screen shall be of 10" VGA color type.
2.	The display screen shall have 256 color resolution.
3.	The display screen shall also support touch screen facility.
4.	The speakers shall support Yamaha codecs.
5.	The keypad shall consist of 16 tactile keys.
6.	There shall be 8 tactile function keys.
7.	The keyboard will be weather resistant.
8.	The transaction receipt shall be 3.1" × 6".
9.	The statement receipt shall be 4.2" × 12".
10.	The deposit envelopes shall be 9" long and 4" wide.
3.2 Hardware interfaces:
There are various hardware components with which the machine is required to interact. Various hardware interface requirements that need to be fulfilled for successful functioning of the software are as follows-
1. The ATM power supply shall have a 10/220 V AC manual switch.
2. The ATM card should have the following physical dimensions-
o Width –             85.47mm-85.72mm
o Height -             53.92mm-54.03mm
o Thickness -       0.76mm-0.08mm
3. The card reader shall be a magnetic stripe reader
4. The card reader shall have Smart card option.
5. The slot for a card in the card reader may include an extra indentation for the embossed area of the card. In effect it acts as a polarization key and may be used to aid the correct insertion orientation of the card. This is an additional characteristic to the magnetic field sensor which operates off the magnetic stripe and is used to open a mechanical gate on devices such as ATMs.
6. There shall be a 40column dot matrix receipt printer.
7. There shall be a 40column dot matrix statement printer.
8. The receipt dispenser shall be a maximum of 4" width and 0.5" thickness.
9. The statement dispenser shall be a maximum of 5" width and 0.5" thickness.
10. The envelope depository shall be a maximum of 4.5" width, 10" length and 0.5" thickness.
11. Screen resolution of at least 800X600-required for proper and complete viewing of screens.              	Higher resolution would not be a problem.
3.3 Software interfaces:
In order to perform various different functions, this software needs to interact with various other software. Software requirements at the end user are:
Operation systems
•	Windows XP
•	Windows 7, 8 etc.
3.4 Communication protocols and interfaces:
The machine needs to communicate with the main branch for each session for various functions such as login verification, account access etc. so the following are the various communication interface requirements that are needed to be fulfilled in order to run the software successfully-
1.	The system will employ dial-up POS with the central server for low cost communication.
2.	The communication protocol used shall be TCP/IP.
3.	Protocol used for data transfer shall be File Transfer Protocol. (FTP)
4. System Features: 
An automated teller machine (ATM) is an electronic banking outlet that allows customers to complete basic transactions without the aid of a branch representative or teller. Anyone with a credit card or debit card can access cash at most ATMs. When a new person wants to register himself, he needs to first go through from all important documents. The system keeps track of all this information of that person in the centralized database. This database can be maintained and managed by the admin. Then a person can login into the system.
The following list offers a brief outline and description of the main features and functionalities of the ATM software system.
4.1 Authentication:
4.1.1 Description and priority
The ATM provides access to the banking system services. In order for a customer to
perform a transaction with the bank the system needs to validate the user through
their user credentials- a unique account number and pin.
This feature is of high priority since it is the starting point of the user access the
system.
4.1.2 Action/Result The response/stimulus for different class of users are
o	Welcome- welcome message
o	Please enter your account number: user login credential
o	Enter your pin: user login credentials
4.1.3 Functional Requirements
The banking system provides services to a large number of users. The system should
identify individual users of the banking system by the account number and account
pin.
o	Input: Account Number, Account PIN
o	Output: Main Menu
4.2 Banking transactions
4.2.1 Description and priority
The utility is executable from the main menu displayed numbered options. It enables various users to request balance enquiry, perform withdrawals and carryout deposits.
4.2.2 Action/Result
The response/stimulus for the different classes of users are:
1)	Balance enquiry option: the screen displays the user's account balance
2)	Withdrawal Option: The screen displays a menu containing standard withdrawal amounts: $20 (option 1), $40 (option 2), $60 (option 3), $100 (option 4) and $200 (option 5). The menu also contains an option to allow the user to cancel the transaction (option 6).
3)	Deposit feature: The user enters a deposit amount or 0
4.2.3 Functional Requirements
The system should be able to perform banking transactions from the main menu that the user selects at the ATM.
o	Input: Main Menu Option
o	Output: Executed Banking transaction
 
4.3 Verify withdrawals and deposits
4.3.1 Description and priority
This feature enables users not to overdraw their accounts and update their accounts when deposits have been carried out. If the user makes a balance inquiry, the screen displays the user's account balance.
4.3.2 Action/Result
If withdrawn amount chosen is greater than users account balance: the screen should display this to the user If the withdrawn amount is acceptable: The ATM proceeds to the next withdrawal step If the user deposits an envelope.The amount is add to the users bank balance but not available for withdrawal until physical verified
Functional requirement
The system should be able to verify the withdrawals and deposits.
o	Input: withdrawal or deposit
o	Output: ATM proceeds to the next step of transaction or displays message of failure to proceed to the next step.
4.4 User exit interface
4.4.1 Description and priority
The feature enables the user to exit the system and to display the welcome message for the next
user.
4.4.2 Action/Result
Exit the system (option 4): thank you message, then display the welcome message for the next user
4.4.3 Functional requirement
The system should log out the user to control access the users bank account
o	Input: exit the system (option 4).
o	Output: thank you message, then display the welcome message for the next user.
 
4.5 Security Breach Prevention
4.5.1 Description and priority
When any kind of external attack or physical devices placed in card slots to capture information from swiped cards, the atm machine stops all the transactions as soon as possible and sends an emergency signal to the server. 
4.5.2 Action/Result
Security Bridge stops all the transactions and send an emergency message to the server , and the action is taken as soon as possible.
4.5.3 Functional requirement
The system should log out the user to control access the users bank account
o	Input: Account Number, Account PIN
o	Output: Emergency shut down 
4.6 ATM Error 
4.6.1 Description and priority
In case the money is stuck in the ATM, it is reported to the bank or card issuer immediately. If the customer inform the bank, the server then take suitable steps to give money back to the customer. And ,If the ATM do not have enough money for transaction then an emergency message is sent to the server and stops all the transaction.
4.6.2 Action/Result
As soon as the customer give the response to the server , then the server give the money back in the account of the customer which was unable to get by the customer. And if the ATM has balance shortage then money is sent to the ATM by the bank.
4.6.3 Functional requirement
The system should log out the user to control access the users bank account
o	Input: withdrawal or deposit
o	Output: Insufficient balance or error message 
 
 5. Other Nonfunctional Requirements
5.1 Performance Requirements
5.1.1 Capacity
•	The ATM shall provide customers a 24-hour service.
5.1.2 Dynamic requirements
•	The card verification time must not exceed 0.8 sec. under normal server workload and 1 sec. under peak server workload.
•	The pin number verification time must not exceed 0.3 sec. under normal server workload and 0.5 sec. under peak server workload.
•	Account balance display time must not exceed 2 sec. under normal server workload and 3 sec. under peak server workload.
•	Account balance transfer time must not exceed 3 sec. under normal server workload and 4 sec. under peak server workload.
•	Cash withdrawal transaction time must not exceed 4 sec. under normal server workload and 5 sec. under peak server workload.
•	Deposit transaction time after insertion of the deposit envelope must not exceed 5 sec. under normal server workload and 6 sec. under peak server workload.
•	Receipt printing time after must not exceed 3 sec. under normal server and peak server workload.
•	Touch screen and button response time must not exceed 5000ms.
•	Credit card advance time must not exceed 6 sec. under normal traffic and server and peak traffic and server workload.
5.1.3 Quality 
The primary objective is to produce quality software. As the quality of a piece of software is difficult to measure quantitatively, the following guidelines will be used when judging the quality of the software: 
•	Consistency – All code will be consistent with respect to the style. (This is implied when adhering to the standard).
•	Test cases – All functionality will be thoroughly tested.
5.2 Safety Requirements
•	Must be safe in physical aspect, say in a booth
•	Must be sealed to the floor to prevent any kind of theft
•	There must be a guard just outside the booth for manpower security
 
5.3 Security Requirements
•	The system shall be compatible with AIMS security standards.
•	The system shall have two levels of security i.e. ATM card and pin verification both authenticated.
•	Users are advised to change their PIN on first use.
•	Users are advised not to tell their PIN to anyone.
•	The password shall be 5-12 characters long.
•	Passwords shall not contain name of customers as they are easy to
be hacked.
•	Passwords can contain digit, hyphen and underscore.
•	User should be provided with only three attempts for login failing which his card needs to be blocked.
•	There shall be a security camera installed near the ATM.
•	There shall be a secured cash vault with a combination locking system.
•	The product cabinet cover shall be manufactured using Fiber glass for security purposes.
5.4 Software Quality Attributes
•	Easy to learn usage for an ordinary person i.e. within 10 minutes.
•	Easy to understand operation from an engineering perspective i.e. one week.
•	The system will be down for 30 minutes in each 24-hour cycle.
•	System can be easily integrating with bank system.
•	Software can be installed on a number of ATMs without affecting current operation status.
•	Easy to troubleshoot and maintain in case system fails abruptly.
6. Other Requirements
Appendix A: Glossary
AIMS 		ATM Information Management System.
ATM 		An unattended electronic machine in a public spot, associated with 	an 			information framework and related gear and actuated by a bank client to 			acquire money withdrawals and other financial administrations.
Braille		An arrangement of composing and printing for dazzle or outwardly 			hundred People, in which fluctuated courses of action of raised dots 			representing letters and numerals are recognized by touch.
CDMA 	Code Division Multiple Access, a reliable data communication protocol.
Dial-Up POS	A message format for low cost communications.
Internet 	An interconnected system of networks that connects computers around the 		world via the TCP/IP protocol.
Smart Card 	A card without hardware which stores the user’s private keys within 			a tamper proof software guard.
T-Keyboard	Special keyboard designed to aid the visually impaired.
TCP/IP 	Transmission Control Protocol/Internet Protocol.	