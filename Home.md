**Contribution**<br>
Dukkipati, Sri Sai Nithin Chowdary (ChatBot implementation,Video)<br>
Kolluri, Nikhitha (UI pages, video, Documentation)<br>
Peddakam, Dileep Reddy (UI pages, Documentation)<br><br><br>
**AI BASED CHATBOT SURVEY**<br>
![CHAT main](https://user-images.githubusercontent.com/54405951/66356295-1a45e100-e930-11e9-84ee-a79ffb36c2f2.jpg)

 
Contributed by:
Sri Sai Nithin Chowdary Dukkipati-05<br>
Nikhitha Kolluri-12<br>
Dileep Reddy Peddakam-20<br>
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
 
![1](https://user-images.githubusercontent.com/54405951/66356270-1023e280-e930-11e9-89b6-ca7052bed95a.png)
3.	We have implemented ChatBot.
 ![2](https://user-images.githubusercontent.com/54405951/66356273-11eda600-e930-11e9-9614-1b3fc9be17cf.png)

4.	Registration page. First any user has to get registered to create an account.
 
![3](https://user-images.githubusercontent.com/54405951/66356297-1a45e100-e930-11e9-9ae3-f39888e8f287.png)
5.	After filling all the mandatory fields.
 ![4](https://user-images.githubusercontent.com/54405951/66356298-1a45e100-e930-11e9-9a3d-742240a15bb6.png)

6.	If all the fields are correct, account will be created and will be redirected to login page.
 ![5](https://user-images.githubusercontent.com/54405951/66356299-1a45e100-e930-11e9-9599-3e6ee587eeaa.png)


7.	After giving the created account credentials it will redirect to the dashboard page. Currently we are logging in to the global admin account.
 ![6](https://user-images.githubusercontent.com/54405951/66356300-1a45e100-e930-11e9-872c-154692179a0b.png)

8.	The following is the global admin dashboard page.
 ![7](https://user-images.githubusercontent.com/54405951/66356301-1a45e100-e930-11e9-9661-a779c42f7cc7.png)

9.	Global admin has the right to add, edit or delete the organizations. 
 ![8](https://user-images.githubusercontent.com/54405951/66356278-1914b400-e930-11e9-8a80-96871319a211.png)

10.	After clicking on add organizations, below division get loaded with text fields to fill. After filling all the details and click on add, the details will get added showing an alert message that the details of organization got added.
  ![9](https://user-images.githubusercontent.com/54405951/66356279-1914b400-e930-11e9-9515-3893f7e657a3.png)
11.	After clicking on edit organizations, a drop down gets displayed. You can select an organization from the drop down and click on edit.
  ![10](https://user-images.githubusercontent.com/54405951/66356280-1914b400-e930-11e9-82bd-9ebdb3e7ae20.png)
12.	After clicking on edit page, all the values would get populated in the below displayed division. We can modify the details and click on save button.
 ![11](https://user-images.githubusercontent.com/54405951/66356281-1914b400-e930-11e9-8895-cd11c0ff772e.png)
13.	Delete Organization. If the admin wants to delete the organization, he can select the organization he wants to delete from the dropdown and click on delete button.
 ![12](https://user-images.githubusercontent.com/54405951/66356282-19ad4a80-e930-11e9-948a-0f7cb0bdabfc.png)
14.	After clicking on delete, the organization gets deleted and an alert box gets displayed saying that the organization is deleted successfully. 
 
![13](https://user-images.githubusercontent.com/54405951/66356283-19ad4a80-e930-11e9-8f0d-4574fb98a567.png)
15.	Now login with the organization admin credentials. 
![14](https://user-images.githubusercontent.com/54405951/66356285-19ad4a80-e930-11e9-89d6-432a31608e5f.png)
 
16.	The organization admin has the privilege to add, edit or delete professors and add, edit or delete questions. On clicking add professors, the division gets displayed where we can add the professor.
 ![15](https://user-images.githubusercontent.com/54405951/66356286-19ad4a80-e930-11e9-88a2-88ae188eea45.png)

17.	We can edit the professor details by clicking on edit professor. 
 ![16](https://user-images.githubusercontent.com/54405951/66356287-19ad4a80-e930-11e9-82ec-8ce3765a336b.png)
18.	After selecting the professor name from the dropdown and clicking on edit, all the professor details gets populated, we can edit the details and click on save button where all the updated details gets reflected.
 ![17](https://user-images.githubusercontent.com/54405951/66356288-19ad4a80-e930-11e9-95d0-8c22d62e6d9f.png)
19.	To delete the professor details, click on delete professors. Select the professor name from the dropdown and click on delete. The selected professor details gets deleted.
 ![18](https://user-images.githubusercontent.com/54405951/66356289-19ad4a80-e930-11e9-8310-9ae9940347c9.png)
20.	The way in which the professor details got added, edited and deleted, questions also can be added, edited and deleted by the organization admin.
 ![19](https://user-images.githubusercontent.com/54405951/66356290-19ad4a80-e930-11e9-9f36-b7348f941b29.png)
 
 

21.	By logging in with the professor credentials, the professor dashboard gets displayed.
 ![20](https://user-images.githubusercontent.com/54405951/66356291-19ad4a80-e930-11e9-88bf-06ff826127ec.png)
22.	Below is the dashboard of the professor, where he can select the question set, role, duration, evaluation object, course name, student email addresses and on click of add button an email is to sent to all the mentioned addresses(which is the future implementation.)
 ![21](https://user-images.githubusercontent.com/54405951/66356292-1a45e100-e930-11e9-8da0-57881de8ea65.png)
23.	To select the question set, click on the Question Sets button. A pop up dialog box gets displayed, where you can select the question set which is to be sent through the emails to the students for feedback.
 ![22](https://user-images.githubusercontent.com/54405951/66356293-1a45e100-e930-11e9-9f22-ce3c3896e385.png)
24.	On clicking on the survey link received by the students (which will be implemented in future), the below shown chat bot gets displayed. The chat bot asks the questions in an interactive way, 
![23](https://user-images.githubusercontent.com/54405951/66356294-1a45e100-e930-11e9-89d1-723a8f54d30d.png)
 ![ChatBotUI 3](https://user-images.githubusercontent.com/54405951/66356831-2468df00-e932-11e9-94ce-0db49fc938af.png)
25.	the students need to answer the survey question which would be recorded for sentimental analysis (future implementation.)
Class Diagram
 ![Screenshot (189)](https://user-images.githubusercontent.com/54405951/66371305-70367b00-e968-11e9-818d-4255c1d41df6.png)

Sequence Diagram
 
![Screenshot (195)](https://user-images.githubusercontent.com/54405951/66371313-74629880-e968-11e9-933f-399b7468d7f0.png)

UseCase Diagram
 
![Screenshot (193)](https://user-images.githubusercontent.com/54405951/66371341-7f1d2d80-e968-11e9-9b06-5eda4937292b.png)
•	User Stories:
 
![userStories](https://user-images.githubusercontent.com/54405951/66371219-41200980-e968-11e9-92e9-b7997d924ea1.PNG)
•	Unit Testing:
Test cases:
 
![testcases](https://user-images.githubusercontent.com/54405951/66371238-4c733500-e968-11e9-8118-b5cb8470e3b2.PNG)
•	Wireframes
o	Login Wireframe
 ![w1](https://user-images.githubusercontent.com/54405951/66371241-4c733500-e968-11e9-8bde-db83f758f84a.PNG)
o	Registration Wireframe
 ![w2](https://user-images.githubusercontent.com/54405951/66371243-4d0bcb80-e968-11e9-8ba2-7c89d89cfd1c.PNG)

o	Global Admin Dashboard
 ![w3](https://user-images.githubusercontent.com/54405951/66371242-4d0bcb80-e968-11e9-956b-9ad5ca86ec57.PNG)
o	Organization Admin Dashboard
 ![w4](https://user-images.githubusercontent.com/54405951/66371234-4bda9e80-e968-11e9-8fbe-ba411df25b88.PNG)
o	Professor Dashboard
 ![w5](https://user-images.githubusercontent.com/54405951/66371236-4c733500-e968-11e9-9ccb-b5c20b1ff422.PNG)
ZenHub Screenshots:
![z1](https://user-images.githubusercontent.com/54405951/66371237-4c733500-e968-11e9-8181-f38d9fd8de87.png)
 ![Z2](https://user-images.githubusercontent.com/54405951/66371235-4c733500-e968-11e9-9e63-850af37c5e6d.png)
![z3](https://user-images.githubusercontent.com/54405951/66371244-4d0bcb80-e968-11e9-8330-b35f88c33116.png)
 

 
Increment 1 video link
https://drive.google.com/open?id=1m6AcQS5RObVTklU2FSmw-Jc1VCzk0BmZ

Increment 1 githubLink
https://github.com/ntihindukkipati/CHATBOT-ADMIN.git;
https://github.com/ntihindukkipati/CHATBOT.git;

Increment 1 wiki-Link
https://github.com/ntihindukkipati/CHATBOT-ADMIN.wiki.git;
https://github.com/ntihindukkipati/CHATBOT.wiki.git


