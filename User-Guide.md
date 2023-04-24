# Installation
* First, [install Meteor](https://docs.meteor.com/install.html). 
* Second, go to https://github.com/Cash-Companion/Cash-Companion, and click the “Code” button.
* Third, click the “Clone or download” button to download Cash Companion to your local file system. Using GitHub Desktop is a great choice if you use MacOS or Windows.
* Fourth, cd into the app/ directory and install the required libraries
 

![image](https://user-images.githubusercontent.com/89613859/234091164-547434a5-797f-4e0b-99be-a707cd003488.png)
 

# Running App
* After installation, you can run the application by typing `meteor npm run start`.
 

![image](https://user-images.githubusercontent.com/89613859/234091414-4e694c2b-3c30-47a3-91f8-aab852b62d5c.png)
 

* Running the application for the first time will add default users/default admin/ default data
 

![image](https://user-images.githubusercontent.com/89613859/234091540-f6d53fe6-1839-4249-9fd8-2aa978cd59fb.png)
 

# Application
## Landing Page
The landing page provides an overview of our website's fundamental features. New users can create a new account by clicking on the signup button while existing users can log in by clicking on the login button. The signup button is only visible to non-logged-in users. 
 

![image](https://user-images.githubusercontent.com/89613859/234091837-ff3cb4bc-b3b6-4f7f-a4b7-0e0288e75792.png)
 
 

## Signup Page
The sign-up page enables users to register and create a new account by entering their first name, last name, email address, and password.
 

![image](https://user-images.githubusercontent.com/89613859/234092101-9171b74f-576d-4844-b020-d4949d0e8382.png)
 
 
## Signin Page
On the sign-in page, users can log in to their accounts by entering their credentials. If a user does not have an account, they can click on the register button to navigate to the sign-up page and create a new account.
 


![image](https://user-images.githubusercontent.com/89613859/234092922-1983ebec-65d6-4bed-9093-31364f01e559.png) 
 
 
## Add Spending Page
Users can add new spending by entering the name, date, category, amount, and description. 
 
 

![image](https://user-images.githubusercontent.com/89613859/234093203-aef6db18-2153-4bbc-8be8-fc592116e0eb.png)
 
 
## My Spending Page
The page enables users to view all the expenses associated with the active account and provides options to add, edit, or remove them. The total amount spent for each spending category is automatically computed and displayed, along with the corresponding pie chart with the amount.
 
 

![image](https://user-images.githubusercontent.com/89613859/234105129-e3459441-ee5b-47c2-8777-730b57e97264.png)
 
 
 
## Edit Spending Page
The user has the ability to modify a spending record by altering the name, amount, date, category, and description.
 
 

![image](https://user-images.githubusercontent.com/89613859/234129147-22d1991c-0b80-4f03-bb45-8d233cb64936.png)
 
 
## Delete Spending
The user is capable of removing the spending record.
 
 

![image](https://user-images.githubusercontent.com/89613859/234129362-e11d519f-fbaa-4c50-994f-2cb73fe2d3cd.png)
 
 
## Manage User Account
The administrator has the authority to delete user accounts, while users must make a request to the administrator to have their accounts deleted.
 
 

![image](https://user-images.githubusercontent.com/89613859/234129656-4ff4e9ab-826d-4188-b43d-c553649d8cd3.png)
 
 
# Security notes, caveats, and disclaimers
 
To safeguard the sensitive information of users, we refrain from storing extraneous data such as social security numbers. Additionally, we offer users the option to have their account deleted in the event that they no longer wish to utilize our application (by requesting the administrator). Please note that the developers hold no responsibility for any potential consequences resulting from the usage of this application.
 

# License

MIT License

Copyright (c) 2019

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
