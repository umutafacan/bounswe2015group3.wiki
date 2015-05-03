#summary Cases which shows the major functionalities of the system.

= Use case diagram =

http://i.imgur.com/CVMiYcz.jpg?1?1729

= Use Case #1 =
 * * Name:* Registering to the applciation
 * * Actors:* Guest (will become member)
 * * Purpose:* To register to the application
 * * Preconditions:*
  # Actor shall have a valid e-mail address and username which is not registered before.
 * * Steps:*
  # Guest views the site or the app. 
  # Guest shall clicks Sign Up to be registered. 
  # Guest shall writes e-mail address and password.
  # Guest  shall accepts Terms and Conditions. 
  # Guest shall clicks complete button. 
  # The application will send an e-mail to the actor for the confirmation.
  # Guest shall verify the e-mail address

 * * Postconditions:*
  # A member account created on the system.
 * *Exceptions:*
  # E-mail address doesn’t belong to Boğaziçi University and CMPE. 
  # Password is not strong enough. 

= Use Case #2 =
 * * Name:* Logging in
 * * Actors:* Members
 * * Purpose:* To login
 * * Preconditions:*
  # Member shall has an active account for this platform.
  # Member shall provide correct e-mail address and password.

 * * Steps:*
  # Member will enter his/her boun e-mail address and password
  # System checks these credential correct or not, and informs the member about this check

 * * Postconditions:*
  # Member will login to the system and see his/her  homepage if the credentials are correct.
  # Member will stay in the login page and ‘Forget your e-mail address or passward’ warning will be shown if the credentials are not correct.

= Use Case #3 =
 * * Name:*Forgot password
 * * Actors:* Members
 * * Purpose:* To create a new password after forgot password
 * * Preconditions:*
  # Member shall has an active account and valid e-mail password.
 * * Steps:*
  # Member will choose “forgot password” option.
  # Member will be directed to the “forgot password” page.
  # Member will enter his/her e#mail address.
  # System will check if the e#mail address belongs to a registered member.
  # System will send an e#mail to the member including the new password creating page link.
  # Member will go to the link and enter new password.

 * * Postconditions:*
  # The password of the member will be updated in the system.

= Use Case #4 =
 * * Name:* Changing password
 * * Actors:* Members
 * * Purpose:* To change password 
 * * Preconditions:*
  # Member shall has an active account and valid e#mail password.
  # Member shall log in to the application

 * * Steps:*
   # 	Member will choose “update your profile” option on the his/her profile page
   #	Member will choose “change password” option.
   #	Member shall write the password to the ”old password” textbox
   #	System will check if written password is correct or not
   #	Member shall write the new password to the “new password” textbox
   #	System will check if written password is strong enough
   #	Member shall click the button “Save Changes”

 * * Postconditions:*
  # The password of the member will be updated in the system.

= Use Case #5 =
 * * Name:* Changing information profile page
 * * Actors:* Members
 * * Purpose:* To update basic information of members
 * * Preconditions:*
  # Member shall be logged in.
 * * Steps:*
  # Member will choose “update your profile” option on the his/her profile page
  # Member will make any changes on his/her profile
  # System checks whether there is invalid changes and inform the member
  # Member shall click  “save changes” button  .

 * * Postconditions:*
  # System will update all changes on an member 

= Use Case #6 =
 * * Name:* Changing privacy settings of profile
 * * Actors:* Members
 * * Purpose:* To change privacy settings of a member
 * * Preconditions:*
  # Member shall be logged in. 
 * * Steps:*
  #	Member will choose “update your profile” option on the his/her profile page
  #	Member will choose “privacy settings” option 
  #	Member will make any changes on these settings
  #	System checks whether there is invalid changes and inform the member
  #	Member shall click  “save changes” button  .

 * * Postconditions:*
  # The system checks the privacy settings of a member
  # According to these settings, profile pages of members will be seen or not  from other people(guests,members or specific people)


= Use Case #7 =
 * * Name:*  Searching(by member name, event name, group name and tag)
 * * Actors:* Members/Guests
 * * Purpose:* To searche a member, event, group or a tag
 * * Preconditions:* 
  # There should be a textbox can be used in every pages of site .
  # There should be a algorithm that performs best performace searches. 

 * * Steps:*
  #	Member or guest enters the word that he/she wants search to “search” textbox
  #	Member or guest clicks the search button
  #	Member or guest sees all the results 

 * * Postconditions:*
  # The system should remember what a member searched before to offer him/her more accurate results 

= Use Case #8 =
 * * Name:* Creating a group
 * * Actors:* Members
 * * Purpose:* To create a group according to member’s decisions
 * * Preconditions:*
  # Member shall have a registered account.
  # Member shall log in to the application.

 * * Steps:*
  #	There should be new window pops up after a member clicks the “create a group” button in his/her profile page.
  #	There should be enough functionality on this window to let the member make all decisions about settings of this group like name, description and privacy of the group.
  #	There should be “add photo” button to let the member upload a photo to make it group photo, optionally. 
  #	There should be list of textboxes for e#mail addresses of people that admin member wantsto invite to this group. 

 
 * * Postconditions:*
  # The system shall  create this group and take admin member to the group page.
  #  The system shall make necessary changes in databases about criterion of the group


= Use Case #9 =
 * * Name:* Updating information of a group page
 * * Actors:* Members
 * * Purpose:* To update information of a group page 
 * * Preconditions:*
   # Member shall log in to the application.
   # Member shall be admin of the group

 * * Steps:*
  #	Admin of the group shall click the button “update information” of the group page
  #	The same window in creation of the group page will open again. 
  #	Admin of the group will update information of the group 
  #	After the changes, admin shall click the button “Save Changes” 

 * * Postconditions:*
  # The system should update changeson this group and take admin member to the  group page.
  # The system should make necessary changes in databases about updatemember of the group


= Use Case #10 =
 * * Name:* Changing privacy settings of a group
 * * Actors:* Members
 * * Purpose:* To set privacy seeting of a group
 * * Preconditions:*
  # Member shall have a registered account.
  # Member shall log in to the appliction.
  # Member shall be a participant of the group.
  # Member shall have the authority to set the privacy settings.
 * * Steps:*
  # Member shall go to the group page.
  # Member shall click on the change privacy settings button.
  # Member shall change privacy settings as s/he wishes.
  # Member shall submit the changes.
 * * Postconditions:*
  # The application shall set the changes.
  # The application shall notify members of the group that the privacy settings have been changed.

= Use Case #11 =
 * * Name:* Deleting a group
 * * Actors:* Members
 * * Purpose:* To disband a group
 * * Preconditions:*
  # Member shall have a registered account.
  # Member shall log in to the application.
  # Member shall be a participant of the group.
  # Member shall have the authority of deleting the group.
 * * Steps:*
  # Member shall go to group page.
  # Member shall click on the delete group button.
 * * Postconditions:*
  # The application shall notify member of the group that the group has been disbanded.
= Use Case #12 =
 * * Name:* Logging out
 * * Actors:* Members
 * * Purpose:* Logging out
 * * Preconditions:*
  # Member should be logged into the system.
 * * Steps:*
  # Member clicks log out.
 * * Postconditions:*
  # The members has logged out.
= Use Case #13 =
 * * Name:* Creating an event
 * * Actors:* Members
 * * Purpose:* To organize an event
 * * Preconditions:*
  # Member shall have a registered account.
  # Member shall log in to the application.
 * * Steps:*
  # Member shall click on the create event button.
  # Member shall fill event creation page appropriatly.
  # Member shall submit his/her event.
 * * Postconditions:*
  # The application will give confirmation message to the member.
  # The application will publish the created event.

= Use Case #14 =
 * * Name:* Subscribing to a group
 * * Actors:* Members
 * * Purpose:* To be up-to-date about the topic of the group
 * * Preconditions:*
  # Member shall have a registered account.
  # Member shall log in to the application.
  # Member shall find a group for herself/himself.
 * * Steps:*
  # Member shall click on the subscribe button.
 * * Postconditions:*
  # The application will add the member to the group.
  # The application will notify the subscribers about any new content in the group.

= Use Case #15 =
 * * Name:* Unsubscribing from a group
 * * Actors:* Members
 * * Purpose:* To leave a group
 * * Preconditions:*
  # Member shall have a registered account.
  # Member shall log in to the application.
  # Member shall be a participant of the group.
 * * Steps:*
  # Member shall click on the unsubscribe button.
 * * Postconditions:*
  # The application will delete the member from the group.
  # The application will not send any notifications about the group to the member.

= Use Case #16 =
 * * Name:* Posting on a group page
 * * Actors:* Members
 * * Purpose:* To post a new content to a group page
 * * Preconditions:*
  # Member shall have a registered account.
  # Member shall log in to the application.
  # Member shall be a participant of the group.
 * * Steps:*
  # Member shall write a post and click on the post button.
 * * Postconditions:*
  # The application will put the post on the group page to publish the post.

= Use Case #17 =
 * * Name:* Showing event list
 * * Actors:* Members
 * * Purpose:* To see event list
 * * Preconditions:*
  # Member shall have a registered account.
  # Member shall log in to the application.
 * * Exceptions:*
  # Private events shall not be published.
 * * Steps:*
  # Member shall click on the event list button.
 * * Postconditions:*
  # The application will get published events and list them for the member.

= Use Case #18 =
 * * Name:* Showing member list
 * * Actors:* Members
 * * Purpose:* To see member list
 * * Preconditions:* 
  # Member shall have a registered account.
  # Member shall log in to application.
 * * Exceptions:*
  # Member can not see a member that blocked him/her.
  # Member can not see a member that does not want to be in the list.
 * * Steps:*
  # Member shall click on the member list button.
 * * Postconditions:*
  # The application will get member list and serve it to the member.

= Use Case #19 =
 * * Name:* Inviting someone to a group
 * * Actors:* Members
 * * Purpose:* To invite some to a group
 * * Preconditions:*
  # Member shall have a registered account.
  # Member shall log in to the application.
  # Member shall be a participant of the group.
 * * Steps:*
  # Member shall go to the group page.
  # Member shall click on the invite button.
  # Member shall select a member.
 * * Exceptions:*
  # Invited member shall be accepting invitations.
 * * Postconditions:*
  # Invited member shall accept or reject the invitation.
  # In case of accepting: the application shall add the invited member to the group and notify further content changes.
  # In case of rejecting: The application shall give a message to the member that his/her invitation is rejected.

= Use Case #20 =
 * * Name:* Sharing media
 * * Actors:* Members
 * * Purpose:* To share certain photo, video etc.
 * * Preconditions:*
  # Member shall have a registered account.
  # Member shall log in to the application.
 * * Steps:*
  # Member shall upload the media that s/he wants.
  # Member shall submit the media.
 * * Postconditions:*
  # The application shall get the media and publish it.

= Use Case #21 =
 * * Name:* Changing privacy settings of a group
 * * Actors:* Members
 * * Purpose:* To set privacy seeting of a group
 * * Preconditions:*
  # Member shall have a registered account.
  # Member shall log in to the appliction.
  # Member shall be a participant of the group.
  # Member shall have the authority to set the privacy settings.
 * * Steps:*
  # Member shall go to the group page.
  # Member shall click on the change privacy settings button.
  # Member shall change privacy settings as s/he wishes.
  # Member shall submit the changes.
 * * Postconditions:*
  # The application shall set the changes.
  # The application shall notify members of the group that the privacy settings have been changed.

= Use Case #22 =
 * * Name:* Deleting a group
 * * Actors:* Members
 * * Purpose:* To disband a group
 * * Preconditions:*
  # Member shall have a registered account.
  # Member shall log in to the application.
  # Member shall be a participant of the group.
  # Member shall have the authority of deleting the group.
 * * Steps:*
  # Member shall go to group page.
  # Member shall click on the delete group button.
 * * Postconditions:*
  # The application shall notify member of the group that the group has been disbanded.

= Use Case #23 =
 * * Name:* Joining an event
 * * Actors:* Membera
 * * Purpose:* To involve an event, see event time, place and other participants of the event.
 * * Preconditions:*
  # Member should be logged into the system.
  # Member should not have been added to that event.
 * * Steps:*
  # Member sees or searches for an event and chooses it.
  # Member involves in that event by clicking join button.
 * * Postconditions:*
  # The system adds the member to the event.
  # The system notifies the participants about any new posts in the event.

= Use Case #24 =
 * * Name:* Leaving an event
 * * Actors:* Members
 * * Purpose:* To leave an event
 * * Preconditions:*
  # Member should be logged into the system.
  # Member should have already joined an event.
 * * Steps:*
  # Member looks at his or her events.
  # Member leaves the event by clicking the leave button.
 * * Postconditions:*
  # The member is not joining the event any more.
  # The system does not notify the member about new posts in the event.

= Use Case #25 =
 * * Name:* Posting on an event page
 * * Actors:* Members
 * * Purpose:* Posting on an event page
 * * Preconditions:*
  # Member should be logged into the system.
  # Member should have already joined an event.
 * * Steps:*
  # Member goes to the event page.
  # Member writes a comment or attaches files.
  # Member clicks the post button.
 * * Postconditions:*
  # Other members are notified.

= Use Case #26 =
 * * Name:* Inviting someone to an event
 * * Actors:* Members
 * * Purpose:* Inviting someone to an event
 * * Preconditions:*
  # Member should be logged into the system.
  # Member should have the right to invite someone to an event.
 * * Steps:*
  # Member goes to the event page.
  # Member clicks invite.
  # Member enters the names of the members to be invited.
  # Member clicks done.
 * * Postconditions:*
  # The invited members are notified by the system.

= Use Case #27 =
 * * Name:* Deleting an event
 * * Actors:* Members
 * * Purpose:* Deleting an event
 * * Preconditions:*
  # Member should be logged into the system.
  # Member should have the right to delete the event.
 * * Steps:*
  # Member goes to the event page.
  # Member clicks delete event.
 * * Postconditions:*
  # The members are notified about the deletion.