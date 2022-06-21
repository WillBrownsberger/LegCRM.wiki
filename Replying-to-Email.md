## Learning Options for the Email Reply Interface
* Just do it! Most features of the reply box identify themselves and there is also a help button.
* Get a [4:28 overview on on YouTube](https://youtu.be/8MdsgEiI7wA).
* Read on to go through the annotated screenshot below.

## Annotated Screen Shot of the Reply Interface
![image](https://user-images.githubusercontent.com/8239967/174693476-8b85de98-00fd-42d2-ad64-9c6551ebcb3b.png)

1. Archive Button
* moves messages out of the LegCRM Inbox into the LegCRM Archive; 
* synchronizes the same messages from Inbox to Trash in Outlook;
* does *not* save or update any constituent or activity records.
2. Block Button
* does the same actions as the Archive button but also;
* blocks all future messages from the same sender (and optionally the whole domain) -- messages are silently archived without notifying the sender.
3. Record Button (the check)
* does the same actions as the Archive button but also;
* records an `Email In` activity for the matched constituent or;
* creates a new constituent if unmatched.
* the adjacent `Send` button 
  * does all of the above; 
  * sends the reply message;
  * records an `Email Out` activity for the constituent.
4. Parse Button
* displays the analysis by LegCRM's automated message parser of the constituent's physical address if embedded in the email text.
5. Match Constituent Drop Down
* displays matched constituent or allows manual assignment of constituent match.
6. Assignment Button 
* allows senior staff to [assign emails for reply](https://github.com/WillBrownsberger/LegCRM/wiki/Managing-Email-Assignment).
7. Issue Assignment Drop Down
* user can search existing issues by typing into the drop down and select one to which the incoming email pertains (which will be associated with the `Email In` activity when recorded).
8. Pro/Con Assignment Drop Down
* user can assign the pro or con position of the email as to the assigned issue.
9. View Assigned Issue Button
* opens a new window displaying the issue assigned in the Issue Assignment Drop Down.
* the issue can be edited, but a title change will not show in the Issue Assignment Drop Down box until the screen is refreshed.
10. New Issue Creation Button
* creates a new issue with title equal to the subject line and text equal to the incoming email body;
* assigns the new issue in the Issue Assignment Drop Down.
11. Dear Token Insert Button
* inserts a [dear token](https://github.com/WillBrownsberger/LegCRM/wiki/Personalized-Greetings).
12. Save Reply Template Button
* saves the content of the reply pane (below) as a standard reply for Issue and Pro/Con assigned (items 7 and 8 above);
* flashes green when the content of the reply pane has changed and should be saved.
13. Load Reply Template Button
* loads the saved standard reply for Issue and Pro/Con assigned to the issue;
* flashes green when there is a standard reply available.
14. Help button
* toggles display of a short help screen.




