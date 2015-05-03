#summary Test Cases.
You can see test cases in excel form from [https://docs.google.com/spreadsheets/d/1rlrtcHrLKw1Y0T33QywUwe_gJit--WTQ0uJxVzd-lhc/pubhtml here].

===Test Case ID: TC_1 ===
*Test Priority:* High<br>
*Module Name:* Registration<br>
*Test Title:* Register User <br>
*Description:* Purpose is to check if a user can register to the system <br>
*Test Designed By:* Burak Yılmaz <br>
*Test Design Date:* 28/03/15 <br>
*Test Executed By:* N/A <br>
*Test Execution Date:* N/A <br>
*Pre-conditions:* 
 * Guest shall have a valid e-mail address and username which is not registered before.
 

|| *Steps* || *Test Steps* || *Test Data* || *Expected Result* || *Actual Result* || *Status (Pass/Fail)* || *Notes* ||
||1|| Guest goes to main page or uses application and click on sign up button || URL of the main page , click button || Registration form with empty fields shows up. ||N/A||N/A||N/A||
||2|| Guest writes e-mail address which are not registered before.But he or she leaves a requiered field empty || e-mail = 'ahmet.senturk@boun.edu.tr' || Warning message is displayed to warn the user to fill the empty fields ||N/A||N/A||N/A||
||3|| Guest fills password field according to rules of password. || password = 'asdsdYIu2'  || After checking correction of all these fields, confirmation e-mail is sent. ||N/A||N/A||N/A||
||4|| Guest checks the mail box ||  || Confirmation mail is received ||N/A||N/A||N/A||
||5|| Guest enters to the system by the confirmation link. ||  || Login is successful. Profile page is dispalyed. Guest becomes a member of the application. ||N/A||N/A||N/A||

-----

===Test Case ID: TC_2 ===
*Test Priority:* High<br>
*Module Name:*  Logining<br>
*Test Title:* Login <br>
*Description:* Purpose is to check if a registered member can login to the system. <br>
*Test Designed By:* Burak Yılmaz <br>
*Test Design Date:* 28/03/15 <br>
*Test Executed By:* N/A <br>
*Test Execution Date:* N/A <br>
*Pre-conditions:* 
 * Member shall has an active account for this platform.
 

|| *Steps* || *Test Steps* || *Test Data* || *Expected Result* || *Actual Result* || *Status (Pass/Fail)* || *Notes* ||
||1|| Guest goes to main page or uses application, enters wrong e-mail address or password and click on login button || URL, submit button, e-mail = 'ahmet.senturkk@boun.edu.tr', password = 'asdsdYIu2' , submit button   || Warning message is displayed to warn the user about incorrect e-mail address or password. ||N/A||N/A||N/A||
||2|| Guest enters correct e-mail address or password and click on login button || e-mail = 'ahmet.senturk@boun.edu.tr',password = 'asdsdYIu2' , submit button || Login is successful. Profile page is dispalyed. ||N/A||N/A||N/A||

-------

===Test Case ID: TC_3 ===
*Test Priority:* High<br>
*Module Name:*  Searching <br>
*Test Title:* Search <br>
*Description:* Purpose is to check if basic search works correctly <br>
*Test Designed By:* Burak Yılmaz <br>
*Test Design Date:* 28/03/15 <br>
*Test Executed By:* N/A <br>
*Test Execution Date:* <br>
*Pre-conditions:* 
 * There should be at least one group and event in the system. 
 * There should be an active member using the application.
 

|| *Steps* || *Test Steps* || *Test Data* || *Expected Result* || *Actual Result* || *Status (Pass/Fail)* || *Notes* ||
||1|| User enters a keyword in the search box and clicks the search button  || keyword='basketball' , submit button || Events and groups related to the given keyword 'basketball' are displayed according to the their relation with semantic tagging ||N/A||N/A||N/A||

----------

===Test Case ID: TC_4 ===
*Test Priority:* High <br>
*Module Name:*  Changing Profile <br>
*Test Title:* Change Password <br>
*Description:* Purpose is to check if a user can change his/her password. <br>
*Test Designed By:* Ahmet Enes BAYRAKTAR <br>
*Test Design Date:* 29/03/15 <br>
*Test Executed By:* N/A <br>
*Test Execution Date:* <br>
*Pre-conditions:* 
 * Member shall has an active account and valid email password. 
 * Member shall log in to the application. 


|| *Steps* || *Test Steps* || *Test Data* || *Expected Result* || *Actual Result* || *Status (Pass/Fail)* || *Notes* ||
||1|| Member will choose “update your profile” option on the his/her profile page. || URL , click button  || His/her profile page shows up. ||N/A||N/A||N/A||
||2|| Member will choose “change password” option. || click button || Change password page shows up. ||N/A||N/A||N/A||
||3|| Member shall write the password to the ”old password” textbox. || password = 'asdsdYIu2'  || Member shall fill the blanks correctly. ||N/A||N/A||N/A||
||4|| System will check if written password is correct or not . ||  || Warning message is displayed if is password is not correct. ||N/A||N/A||N/A||
||5|| Member shall write the new password to the “new password” textbox. || password = 'Ilove352' || Member shall fill the blanks correctly. ||N/A||N/A||N/A||
||6|| System will check if written password is strong enough. ||  || Warning message is displayed if password is not strong enough. ||N/A||N/A||N/A||
||7|| Member shall click the button “Save Changes”. || submit button  || Password change is successful page is displayed. ||N/A||N/A||N/A||

===Test Case ID: TC_5 ===
*Test Priority:* Medium <br>
*Module Name:*  Changing Profile<br>
*Test Title:* Update Profile Page <br>
*Description:* Purpose is to check if a user can update his/her profile page. <br>
*Test Designed By:* Ahmet Enes BAYRAKTAR <br>
*Test Design Date:* 29/03/15 <br>
*Test Executed By:* N/A <br>
*Test Execution Date:* <br>
*Pre-conditions:* 
 * Member shall be logged in.
 

|| *Steps* || *Test Steps* || *Test Data* || *Expected Result* || *Actual Result* || *Status (Pass/Fail)* || *Notes* ||
||1|| Member will choose “update your profile” option on the his/her profile page. || URL , click button  || His/her profile page shows up. ||N/A||N/A||N/A||
||2|| Member will make any changes on his/her profile || role = 'Assistant'  || The changes will be submitted to the system. ||N/A||N/A||N/A||
||3|| System checks whether there is invalid changes and inform the member. || warningMessage = 'You can't change your role until you become an Assistant'  || Warning message is displayed if changes are not valid. ||N/A||N/A||N/A||
||4|| Member shall click “save changes” button. || submit button || The profile page will be updated. ||N/A||N/A||N/A||

--------

===Test Case ID: TC_6 ===
*Test Priority:* Medium <br>
*Module Name:*  Changing Profile<br>
*Test Title:* Changing Privacy Settings <br>
*Description:* Purpose is to check if a user can change his/her privacy settings <br>
*Test Designed By:* Ahmet Enes BAYRAKTAR <br>
*Test Design Date:* 29/03/15 <br>
*Test Executed By:* N/A <br>
*Test Execution Date:* N/A  <br>
*Pre-conditions:* 
 * Member shall be logged in 
 

|| *Steps* || *Test Steps* || *Test Data* || *Expected Result* || *Actual Result* || *Status (Pass/Fail)* || *Notes* ||
||1|| Member will choose “update your profile” option on the his/her profile page. || URL , click button  || His/her profile page shows up. ||N/A||N/A||N/A||
||2|| Member will choose “privacy settings” option. || selection option  || Privacy settings page shows up. ||N/A||N/A||N/A||
||3|| Member will make any changes on these settings. || Visibility of profile page = 'Only registered users' || The changes will bu submitted to the system. ||N/A||N/A||N/A||
||4|| System checks whether there is invalid changes and inform the member. || warningMessage = 'Successfully updated'  || Warning message is displayed if changes are not valid. ||N/A||N/A||N/A||
||5|| Member shall click “save changes” button. || submit button  || The privacy settings will be updated. ||N/A||N/A||N/A||

------

===Test Case ID: TC_7 ===
*Test Priority:* High <br>
*Module Name:*  Event settings <br>
*Test Title:* Creating an event <br>
*Description:* Purpose is to check if a user can create an event. <br>
*Test Designed By:* Ahmet Enes BAYRAKTAR <br>
*Test Design Date:* 29/03/15 <br>
*Test Executed By:* N/A <br>
*Test Execution Date:* N/A  <br>
*Pre-conditions:* 
 * Member shall have a registered account.
 * Member shall log in to the application. 
 

|| *Steps* || *Test Steps* || *Test Data* || *Expected Result* || *Actual Result* || *Status (Pass/Fail)* || *Notes* ||
||1|| Member shall click on the create event button. || URL , click button || Create an event page shows up. ||N/A||N/A||N/A||
||2|| Member shall fill event creation page appropriatly. || topic = 'CmpE 352 sınavı' , date = '30/03/15' , isPeriodic = 'No' , period = 'null' , participants = 'Burak Yilmaz, Cem Özen' , tagList = 'sınav, CmpE 352' , content = 'Arkadaşlar yardımınız lazım sınav için ' || Warning message is displayed if the entries are not valid. ||N/A||N/A||N/A||
||3|| Member shall submit his/her event. || submit button  || Event will be displayed in the event list. ||N/A||N/A||N/A||

--------

===Test Case ID:  TC_8 ===
*Test Priority:* High <br>
*Module Name:*  Event settings <br>
*Test Title:* Joining an event <br>
*Description:* Purpose is to check if a user can join to an event. <br>
*Test Designed By:* Ahmet Enes BAYRAKTAR <br>
*Test Design Date:* 29/03/15 <br>
*Test Executed By:* N/A <br>
*Test Execution Date:* N/A  <br>
*Pre-conditions:* 
 * Member should be logged into the system.
 * Member should not have been added to that event. 
 

|| *Steps* || *Test Steps* || *Test Data* || *Expected Result* || *Actual Result* || *Status (Pass/Fail)* || *Notes* ||
||1|| Member sees or searches for an event and chooses it. || URL , keyword = 'parti' , submit button || Search results is displayed. ||N/A||N/A||N/A||
||2|| Member involves in that event by clicking join button. || selection option  || Member will be added to the event. ||N/A||N/A||N/A||

--------

===Test Case ID: TC_9 ===
*Test Priority:* Medium <br>
*Module Name:*  Posting <br>
*Test Title:* Posting on an event page <br>
*Description:* Purpose is to check if a user can post to an event. <br>
*Test Designed By:* Ahmet Enes BAYRAKTAR <br>
*Test Design Date:* 29/03/15 <br>
*Test Executed By:* N/A <br>
*Test Execution Date:* N/A  <br>
*Pre-conditions:* 
 * Member should be logged into the system. 
 * Member should have already joined an event. 

|| *Steps* || *Test Steps* || *Test Data* || *Expected Result* || *Actual Result* || *Status (Pass/Fail)* || *Notes* ||
||1|| Member goes to the event page. || URL || The page of the event shows up. ||N/A||N/A||N/A||
||2|| Member writes a comment or attaches files. || topic = 'CmpE 352 sınavı' date = '29/03/15' content = 'Hallederiz, sesli study de bekliyoruz'  || Member prepares his/her comment. ||N/A||N/A||N/A||
||3|| Member clicks the post button. || submit button || Post will be posted in the event page. ||N/A||N/A||N/A||

-------

===Test Case ID: TC_10 ===
*Test Priority:* High <br>
*Module Name:*  Group settings <br>
*Test Title:*  Creating a group. <br>
*Description:*  The purpose is to create a group according to member’s decisions. <br>
*Test Designed By:* Umut Gülsün <br>
*Test Design Date:* 29.03.2015 <br>
*Test Executed By:* N/A <br>
*Test Execution Date:* N/A  <br>
*Pre-conditions:* 
 * Member shall have a registered account. 
 * Member shall log in to the application.
 

|| *Steps* || *Test Steps* || *Test Data* || *Expected Result* || *Actual Result* || *Status (Pass/Fail)* || *Notes* ||
||1|| Member clicks the “create a group” button on his/her profile page.  || click button   || New window pops up with form. ||N/A||N/A||N/A||
||2|| Member fills the form and hits create. || name = 'Hackers' , memberList = 'Ahmet Şenturk , Burak Yilmaz , Bünyamin Ince' , submit button || New group is created.  ||N/A||N/A||N/A||

--------

===Test Case ID: TC_11 ===
*Test Priority:* Medium <br>
*Module Name:*  Group settings <br>
*Test Title:*  Updating information of a group page <br>
*Description:*  The purpose is to update information of a group page  <br>
*Test Designed By:* Umut Gülsün <br>
*Test Design Date:* 29.03.2015 <br>
*Test Executed By:* N/A <br>
*Test Execution Date:* N/A  <br>
*Pre-conditions:* 
 * Member shall log in to the application. 
 * Member shall be admin of the group. 
 

|| *Steps* || *Test Steps* || *Test Data* || *Expected Result* || *Actual Result* || *Status (Pass/Fail)* || *Notes* ||
||1|| Admin of the group shall click the button “update information” of the group page.   || URL , click button  || New window pops up with form. ||N/A||N/A||N/A||
||2|| Member fills the form and hits save. || name =   'Brave Hackers' , submit button  || Group info is updated.  ||N/A||N/A||N/A||

--------

===Test Case ID: TC_12===
*Test Priority:* Low <br>
*Module Name:* Group Settings <br>
*Test Title:*  Leaving a Group <br>
*Description:* The purpose is leaving from a group <br>
*Test Designed By:* Abdurrahman Can Kurtan <br>
*Test Design Date:*  29/03/2015 <br>
*Test Executed By:* N/A <br>
*Test Execution Date:* N/A  <br>
*Pre-conditions:* 
 * User shall be logged in to the system.
 * User shall be a member of the group.

|| *Steps* || *Test Steps* || *Test Data* || *Expected Result* || *Actual Result* || *Status (Pass/Fail)* || *Notes* ||
||1|| Member goes to the group page || URL || The page of the group shows up ||N/A||N/A||N/A||
||2|| Member clicks to leave group button || leave button || User should be left from the group ||N/A||N/A||N/A||

---------