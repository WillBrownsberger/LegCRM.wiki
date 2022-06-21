## The Inbox

LegCRM offers a view of the legislative member's Outlook Inbox (synchronized every minute or two) -- access it by clicking the blue envelope on [the main menu](https://github.com/WillBrownsberger/LegCRM/wiki/Overview-of-LegCRM#core-functions).

It presents the inbox in Gmail-like tabs, appropriate to legislative activity.
* `Individual` is everything not filtered to another category
* `Bulk` is email sent to lists.
* `Gov` is email sent from government addresses (this can be refined with installation code changes)
* `Advocacy` is repetitive email sent from known email generators (and subject lines trained as advocacy subject lines)
* `Assigned` is email assigned for response to the user (or any user for office administrators)
* `Ready` is email assigned for response to the user which the user (or any user for office administrators) feels is ready for review 

The inbox is shown by default in full screen mode, but the x at the top right, exposes the main menu.

Down the left of the inbox are access to certain other lists.
* `Drafts`, `Archive`, `Outbox` and `Sent` are what you would expect them to be, except that `Drafts` does *not* include draft replies originated in the [main reply interface](https://github.com/WillBrownsberger/LegCRM/wiki/Replying-to-Email) -- those drafts stay within that interface until sent or discarded.
* `Saved` lists saved automated replies for incoming emails on particular issues (pro or con).
* `Subjects` shows mappings from subject lines to particular issues (pro or con) [for automation](https://github.com/WillBrownsberger/LegCRM/wiki/Understanding-Email-Automation-in-LegCRM)
* `Blocked` shows the list of blocked individual email addresses and blocked domains
* `Controls` show settings for:
  * Signatures (for the signed in user)
  * Automated replies for non-constituents
  * Forget days (number of days after which subject mappings expire)
  * The effect of [the Dear Token](https://github.com/WillBrownsberger/LegCRM/wiki/Personalized-Greetings) -- Dear/Hi/Hey

![image](https://user-images.githubusercontent.com/8239967/174691584-4f8f4f03-e29c-4e1a-9618-8f46b7c7767f.png)
