
# Software Requirements Specification 
Project: Real Estate Portal

[SRS PDF](https://drive.google.com/file/d/1EEpgwW1KITYqVV0h8Cz-U9HwxWe5KYL4/view?usp=sharing)

Course: CSE327 (Spring 2021)

Section: 10

Group: 9

Prepared by

**Nazifa Tahea (1721905042)**

**Priti Sen (1813013642)**

**Fahima Noor (1912052042)**



Date: 12th March, 2021

Revision History
| Name  | Date | Reason For Changes | Version | 
| ----- | ---- | ------------------ |-------- |
| Fahima Noor  | 10-March 2021  |Drafted document  |1  |
| Priti Sen  | 11-March 2021  |Revised for errors  |2  |
| Nazifa Tahea  | 12-March 2021  |Finalized document  |3  |



 
## 1.	Introduction
### 1.1	Purpose 
The Real Estate Portal site's objective is to act as a medium for the apartment owners and buyers through which these users can find all the apartment listings, and the buyers can quickly look for their dream apartment. Our real estate portal site is intended to be used by people looking for an apartment according to their preference and the owners who are willing to rent or sell their apartment. The product will be beneficial for the buyers as they will get all necessary apartment listings on one site. It will be beneficial for the owners as our portal will help them rent or sell their apartments. The owners can post information about their apartment on the portal, helping them find buyers quickly. The buyers can search for apartments posted on the site and contact the apartment owner if they find an apartment that fits their interests.
### 1.2	Intended Audience
This Software Requirements Specification document will be beneficial for the people accessing the real-estate portal. It is mainly intended for the project developer and end-user of the project. This document will be valuable for the people wanting to understand how the portal is assembled and the purpose it serves. If anyone wants to understand the functions of the portal, they can refer back to this document. It will be helpful for the developers to understand ways the system can be improved and extended. It will help the end-users understand the online real-estate portal system better.
### 1.3	Intended Use
This document is intended to be used by the people who are either maintaining or using the real-estate portal. The whole document should be read to gain a clear understanding of the system. The document is fragmented into different sections to make it easier for anyone to refer back to a particular section of the document instead of rereading the whole document.
### 1.4	Product Scope
The purpose of the real-estate portal is to bring on most of the available apartments under one platform. It becomes difficult to search for apartments from different locations. It will serve as a highly beneficial medium for looking for apartments to rent or buy. They can get to see all the different apartment listings through the portal. It would be beneficial for the users and the owner since they can easily find the right customer. The system's end goal is to speed up the apartment searching and select the process immensely.
The scope of the real estate portal includes the following major vital points:
* 	Both the buyers and the apartment owners will be able to create accounts.
* 	Owners can create posts of their apartments that they are interested in selling or renting.
* 	Buyers can view all the apartment details available inside the portal.
* 	Buyers can search for an apartment according to their preference.
* 	Buyers will get apartment post notifications.
* 	Buyers can contact the owners of the apartment.



1.5	Risk Definitions
The site presents some risks which need to be overcome. Since it is not possible to verify all the information stated on the apartment details, the apartment details' complete authenticity cannot be given by the site. Verifying this information can be a tedious process, and the site cannot do it. Owners can exaggerate their apartment. If buyers want to have complete verification of the apartment details, they will have to visit the apartment by themselves before buying or renting. Another risk is that, since this is open-source, anyone can use the site. So again, the authenticity of the apartment owners and the sellers cannot be confirmed.


## 2.	Overall Description
The online real estate portal serves as a medium for apartment owners and buyers.  It eases the interaction between these two types of users. It benefits them as they will have to go through the apartment buying and renting process. The portal provides a list of available apartments with their detailed description. Anyone searching for real estate can then navigate through the apartment list to find the best match for them.  

### 2.1	User Classes and Characteristics
The system will have two types of user privileges: Owners and Buyers. Owners can access the site by posting apartment details and getting customers quickly. On the other hand, buyers will be able to search for different apartments available in the portal, which might have been tiresome to do without the portal's help.  The main functionalities of these two users are given below.
  
Owner:
* 	Create their account.
* 	Post apartment information.

Buyers:
* 	Create their account.
* 	Search for an apartment.
* 	View available apartment.
* 	Contact the owner.
* 	Get notified when apartment details are posted.


### 2.2	User Needs
There will be two types of users for this portal. The two types of users are apartment owners and buyers. Buyers need to access the portal and see the different types of apartments listed on the site. If they like the apartment, then they can contact the owner. On the other hand, the owners will have the ability to make posts about their apartment. They will provide detailed information about their apartment to help buyers choose. Not only that, the buyers will get notified when apartment postings are done on the site.
### 2.3	Operating Environment
The operating environment that will be used is as listed below:
* 	Server: Localhost
* 	Operating System: Windows
* 	Database: sqlite3
* 	Platform: Python, Django
* 	Version Control: Git, GitHub
### 2.4	Constraints
It is impossible to create such a large-scale project within three months by three people. As a result, only the operational key features will be implemented on the portal. Some constraints may be faced during the database implementation.
### 2.5	Assumptions
It will be assumed that users who will be accessing the site know how to use it. The user is assumed to know how to utilize the necessary functions provided by the project. The user is assumed to have a device to access the site. It is also assumed that the users know English. The user accessing the site will have an internet connection. 
## 3.	Requirements
### 3.1	Functional Requirements

1. As a User
I want to create an account so that I can use the portal through my account and if I make any 
#### Confirmation
* The user has to register first. 
* The user will be asked simple questions like name and password which will be used to create the account.
* The user has to provide the relevant information
* The user must keep the account information in mind for later use.

2. As a User
I want to access the website through my account. I have multiple family members who may access the same portal, so I do not want my viewing or liking of the apartment to get messed up
#### Confirmation
* The user has to register first. 
* After registration, the user has to go to the login page.
* The user will be asked simple questions like the name and password, that the user used to create the portal, for authentication.
* The user has to provide the relevant information
* After verification, the user will be able to surf through the portal.

3. As a user
I want to see the details of the specific apartment that I selected.
#### Confirmation:
* The user will see the full description of the apartment.
* The user will be able to see the images of apartments.
* The user will be able to contact the apartment owner.

4. As a User
I want to be notified about any apartment that is available as per my requirements.
#### Confirmation:
* The user will be able to select the “Notify me” option.
* The user will get a notification based on the given requirements.

5. As a user(owner),
I want to post my apartment details for rent/sale. So that I can advertise my apartments
#### Confirmations:
* Users can register his/her apartment details by filling up the apartment details form.
* After filling up the form they can save it.
* User (owner) can post it when needed.

6. As a user(owner) 
I want to communicate with other users. So that I can sell/rent my apartments.
#### Confirmations:
* Both of the users will be able to send messages.
* They can send their message by clicking on send message option.

7. As a user
I want to ensure that my account is secure. I want to remove any account information when I am done with the portal.
#### Confirmations:
* The user will be able to log out of the portal.
* If they want to again access the portal through their account, they have to sign in again.



### 3.2	Non Functional Requirements
#### 3.2.1	Performance Requirements
The portal will be accessible to all. Thus the system will be built to allow a large number of clients to access at the same time and will ensure that this does not cause any significant effect on the user experience on the site. 
#### 3.2.2	Safety Requirements
The database will be protected and have a backup for recovery purposes in case of any data loss. This will speed up the recovery time of the portal. 


#### 3.2.3	Security Requirements
The real estate portal ensures to protect its client information. The client's data will not be accessible to any other user unless the client himself/herself provides certain information, i.e., the client making contact with the apartment owner. As users will not have any access to other user’s information, they will also not be able to make any changes to other user’s accounts. Every client's account will be password protected so that others cannot access the account. Moreover, a strong password has to be used to protect the account from hacking. The portal will be secured enough to prevent any unauthorized access to the site.
#### 3.2.4	Software Quality Attributes
Availability: The real estate portal will be available to everyone and can be used whenever they want. The system will operate 24/7.

Correctness: The system will maintain the reliability of information from both the owners as well as from the buyers by keeping the system updated. Any bugs found in the system will be corrected immediately.

Maintainability: If any problem arises while using the site, the site will be resolved by the operating team. The project will be kept up to date to ensure the efficiency of the site. More advanced features will be added to enhance the apartment searching procedure. 

Usability: The users can access the portal from the internet. The web interface will be similar to the ones that are most commonly used so that it can be easily used by all. 

