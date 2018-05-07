Welcome to the Aeviternus Website wiki!

**Aeviternus Website**

**1. Introduction**  
Here you will see our wiki page which includes our overview of our Website such as core features, add-on features, and requirements.

**1.1 Purpose**  
The purpose of this wiki page is to give a detailed description of our requirements for our website Aeviternus. As you navigate through our wiki you will gain a better understanding of our website.  


**Core features:**
About Page
Developer Blog Posts
User Login and Registration
User Profile Creation
Contact Form Submission
Account Page and Info Page
Edit Profile Page

**Add On Features:**
* Buy Game Editions(If time permits)  
* Allow Users to Comment on Developer Blog Posts(If time permits)
* Make A forum based on the game(If time permits)
* Allow Users to edit all profile information(If time permits)

**Functional Requirements**  
_2.Working Aeviternus Website_


_Functional Requirement 2.1_ 

**ID:FR1**  
Title: Viewing the Website

Desc: The website should allow for registered or unregistered users to view the home, about, and contact page.

DEP: None

_Functional Requirement 2.2_

**ID:FR2**   
Title: User Registration

Desc: The Website will have a working user registration page that allows the user to register an account to the Django admin portal. The users will be allowed to enter in their username, first name, last name, email, and password.

DEP: FR1


_Functional Requirement 2.3_

**ID:FR3**   
Title: User Login

Desc: The user needs to be able to login into the website to view their profile information and their account page.

DEP: FR1,FR4

**ID:FR4**   
Title: User Logout

Desc: The user needs to be able to logout of the website.
DEP: FR2,FR3

_Functional Requirement 2.5_

**ID:FR5**      
Title: User Account Page    

Desc: The website should allow the user to view their account page information with the option to logout of the website and to edit their profile.

DEP: FR2,FR3,FR4,FR6

_Functional Requirement 2.6_

**ID:FR6**      
Title: Edit Profile Page

Desc: User Should be allowed to edit their profile information, this includes username, first name, last name, email, and a special form to reset their password.

DEP: FR2, FR3, FR4, FR5, FR7

_Functional Requirement 2.7_

**ID:FR7**      
Title: Reset User Password

Desc: The user should be able to reset their password making sure the password is saved correctly and securely by the django admin system.

DEP: FR2,FR3,FR4,FR5,FR6

_Functional Requirement 2.8_

**ID:FR8**  
Title: Contact Form Submission  

Desc: The User should be able to fill out a contact form whether or not they are a registered user. This information should be stored in the Django admin server. The allowed fields are name, email, phone number, and content message.
DEP: None

_Functional Requirement 2.9_

**ID:FR9**  
Title: About Page  

Desc: The User should be able to view the about page where information about the 4 main characters in the game are displayed and can see the characters in their own box with lore enhancements. The characters are the main hero, Veritas, Silvia, and Eslaf.
DEP: None

**3.Website Non-Functional Requirements**

_Non-Functional Requirement 3.1_

**ID:NFR10**    

Title: Web Page Load Times    
Desc: The website pages should load quickly for the user and allow the user to move around pages quickly and with ease.
DEP: None