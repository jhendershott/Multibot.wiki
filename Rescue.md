## Rescue - new in 3.15
New in patch 3.15 is the downed state where you will lose physicalized inventory if you give up, or your time runs out and you will respawn at a hospital. Don't worry we've got you covered with Rescue dispatches!

_!rescue_ - once you are in a downed state and no one from your org can come to get you, and everyone is too busy trolling in global chat to answer you? Well, there have been players living for this very moment! Head to your discord and run this command. You will be prompted for your RSI handle, your location, and any other pertinent information. Then your request will be put out to subscribed medical organizations.

Only 1 person can accept your rescue request - Once this happens you will each be sent a DM with the other's information and they can join your session and come to your aid. You will also be prompted to join their discord in a specific channel and a specific role. Once they assist you feel free to leave that server until you need their aid again.

**Are you an org that has a medical branch?!** !subscribe medical - this will put you on the list to receive rescue requests. FYI, this is a round-robin, each org will have two minutes to respond, if no one from your org responds the request will be deleted from your server and given to the next.


## Subscribe to Medical
**Are you an org that has a medical branch?!**
**!subscribe medical** - this will put you on the list to receive rescue request. FYI, this is a round robin, each org will have two minutes to respond, if no one from your org responds the request will be delete from your server and given to the next. 

### Prerequisites
At this point the following are required:

**Channel named medical-assistance (case-sensitive)**

**Role named Patient (case-sensitive)**

### How Subscription Works 
Once someone requests a rescue, the bot will cycle through subscribed orgs. 
In your medical-assistance channel Multibot will the following message and it will remain there for 5 minutes

![Imgur](https://i.imgur.com/pqW4b0e.png)

If someone is available to take the dispatch they will hit the flashing light emoji.

Then the following steps will occur.
* All rescue messages will be deleted.
* A Dm will be create with the rescuer with the relevant info (handle, discord name, remaining time, location, etc)
* A Dm will be created with the requestor - with the rescuers discord name and the org.
* The requestor will also be asked if they want to temporarily join the rescuing org. 

IF yes - an invite will be sent to the requestor and when they enter they will be given the Patient role

Else - no invite will be sent and the rescuer will need to dm them, and add them in rsi and join their session