Welcome to the CHATBOT wiki!
AI BASED CHATBOT SURVEY


 
Contributed by:
Sri Sai Nithin Chowdary Dukkipati-05
Nikhitha Kolluri-12
Dileep Reddy Peddakam-20
Introduction

Objectives:
1.	Create registration page, which allows the user to select the user role.
2.	User needs to login to access their specific accounts.
3.	After they login, according to their role, the user specific dashboard should be displayed.
4.	Users should be able to perform their user specific activities.
5.	ChatBot should be created and be able to take the survey.
Features:
1.	User first needs to register to this site by providing the information such as account type, email Id, username, password and phone number.
2.	After registering, the user can login into the website.
3.	According to his role, after logging in the user will be redirected to his/her dashboard page.
a.	Global Admin: Global admin will have the right to add, edit or delete organizations.
b.	Organization Admin: He/She can add, edit or delete professors and add, edit or delete questions. He can also select a professor and view his performance chart.
c.	Users: Users can be professors, deans… They can select the question set to get the feedback from the students. 
4.	ChatBot will be able to chat with us. Asking the questions in an interactive way and getting the feedback from them.
Design:
1.	Technologies or languages used in this assignment are
•	Webstorm IDE
•	Npm
•	Angular CLI
•	TypeScript
•	Bootstrap
2.	Created few components such as g-dashboard, l-dashboard, prof-dashboard, login, registration, questions, app to implement all the functionalities.
 

3.	We have implemented ChatBot.
 

4.	Registration page. First any user has to get registered to create an account.
 

5.	After filling all the mandatory fields.
 

6.	If all the fields are correct, account will be created and will be redirected to login page.
 

7.	After giving the created account credentials it will redirect to the dashboard page. Currently we are logging in to the global admin account.
 

8.	The following is the global admin dashboard page.
 

9.	Global admin has the right to add, edit or delete the organizations. 
 

10.	After clicking on add organizations, below division get loaded with text fields to fill. After filling all the details and click on add, the details will get added showing an alert message that the details of organization got added.
  
11.	After clicking on edit organizations, a drop down gets displayed. You can select an organization from the drop down and click on edit.
  
12.	After clicking on edit page, all the values would get populated in the below displayed division. We can modify the details and click on save button.
 
13.	Delete Organization. If the admin wants to delete the organization, he can select the organization he wants to delete from the dropdown and click on delete button.
 
14.	After clicking on delete, the organization gets deleted and an alert box gets displayed saying that the organization is deleted successfully. 
 

15.	Now login with the organization admin credentials. 
 
16.	The organization admin has the privilege to add, edit or delete professors and add, edit or delete questions. On clicking add professors, the division gets displayed where we can add the professor.
 

17.	We can edit the professor details by clicking on edit professor. 
 
18.	After selecting the professor name from the dropdown and clicking on edit, all the professor details gets populated, we can edit the details and click on save button where all the updated details gets reflected.
 
19.	To delete the professor details, click on delete professors. Select the professor name from the dropdown and click on delete. The selected professor details gets deleted.
 
20.	The way in which the professor details got added, edited and deleted, questions also can be added, edited and deleted by the organization admin.
 
 
 

21.	By logging in with the professor credentials, the professor dashboard gets displayed.
 
22.	Below is the dashboard of the professor, where he can select the question set, role, duration, evaluation object, course name, student email addresses and on click of add button an email is to sent to all the mentioned addresses(which is the future implementation.)
 
23.	To select the question set, click on the Question Sets button. A pop up dialog box gets displayed, where you can select the question set which is to be sent through the emails to the students for feedback.
 
24.	On clicking on the survey link received by the students (which will be implemented in future), the below shown chat bot gets displayed. The chat bot asks the questions in an interactive way, 

 
25.	the students need to answer the survey question which would be recorded for sentimental analysis (future implementation.)

