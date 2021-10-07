# Multibot - Your one stop shop Star Citizen Org Discord Bot
# What is Multibot
Multibot is owned and operated by the Star Citizen Org **MULTICORP**. An active multifaceted organization that saw a need to manage and organize different parts of the day to day operations of running an organization such as: Banks, Dispatches/Work orders etc.

## Primary Functions
* Bank
* Loans
* Work Orders
* Fleet Requests

If you want to see a walk through of the commands use
**!multibot-help ** 
- this will walk you through the commands you're looking for. You can also see details below

### Handle
**!handle** - In MULTICORP we wanted to have each of our discord nicknames to match our RSI handle so we this as an easy way to update your nickname. This was mostly due to the rank structure which the bot handled, but is specific to MULTICORP. If you would like info on that please reach out.


### Bank
The following command is related to all things bank. In MULTICORP we have an SC mule account that acts as the bank, we transfer credits and merits to that account which is accessible by all of the admin ranks within the org. You may choose to go this route, or some other but this can be a useful tool to keep track of your transactions

**!bank balance** - displays your bank balance of credits and merits. It will also display the top contributors for each type

*!bank deposit** - Prompts you to deposit credits and merits

> You can also use 

>>**!bank deposit [amount] [type: credits or merits]**

>>**!bank deposit [amount]**

>>**!bank deposit [another user] [amount]** in the case that you want to deposit on behalf of someone else.

**Please note: Someone in your org needs the role of Banker. These people will approve transactions and are the only people that can withdraw**

**!bank withdraw** - Prompts you for the amount of credits or merits to withdraw from the bank. These do not get deducted from anyones account

**!bank reconcile** - If for some reason your count gets off you can reconcile it and put the correct amounts of credits and merits. This does not increase or take away any individuals contribution amount

![Imgur](https://i.imgur.com/kWwYpWH.png)

### Dispatch
This functionality is growing and will come in real handy as gameplay continues to grow. This is a way to handle collecting of gathering resources but it's also a way to add some rp and immersive elements to org play. Currently we support - Mining, Shipping, Trading and 'Military', for tasks such as bounties etc. If you see any more types you want please create a feature request on this github

**!dispatch** -  Will prompt you for the type of dispatch you would like to pick up.

**!dispatch add**- Prompts you through the steps to create a new dispatch _I suggest having this in a private channel as not to spam members_

**!dispatch [type]**- Examples are: trade, trading, mine, mining, ship, shipping, roc mining, hand mining, and military

**!dispatch view** - Displays all work orders that you have accepted and are not completed.

**!dispatch log**- Prompts you to log work against a work order

![Imgur](https://i.imgur.com/lp92Owu.png)

### Fleets
As your orgnization grows the need to purchase ships for the fleet grows as well. Maybe you're a medical org and you're going to need a fleet of cutlass reds, maybe you're a military org and need a couple hammerheads to protect your 890 Jump. Whatever the case may be, as your bank grows the need to use those funds to grow the org grows as well. Using Fleet Request commands you can keep up with those needs *To be added: The ability to manage that fleet*

**!fleet request** creates a new record of a ship requested for your fleet. You will include the make and model as well as the total price for the ship and an image to really wow your benefactors and get people to donate 

**!fleet view** displays all open fleet requests

**!fleet fund** This is very similar to the bank deposit but it's showing that a person is donating these funds specifically to a ship type. For example: If you need a mole for mining, your military minded members may not want to donate towards that, but industrial minded folks want it sooner so they will deposit directly to that ship.

**!fleet complete** Marks a given fleet request as complete and removes it from the view 

![Imgur](https://i.imgur.com/HqxerwM.png)
*In the embed an image from only one of the ships you're requesting will be displayed*

###Loans
While the org is growing, your bank account is swelling and your corporate fleet is growing individuals may want to take out a loan for their personal ships. This may be to buy a new ship, maybe components, maybe a small loan to get them back on their feet after a particularly rough bout with pirates. That's where loans come in.

**!loan request** A user will be prompted to create a loan. You will be prompted to enter the amount you want to borrow and then whether you want to pay a Flat rate or a percentage. A higher percentage will attract those with credits they want to invest. For example: I want to buy a Misc Prospector but I also need credits for a bigger mining head, faster QT drive and modules. So I'm going to borrow 2,500,000. Since I know I can make that back on those sweet sweet quantanium yields I'll chose a percentage and propose 15% (wow that's a lot, yeah but I'm gonna make bank so, who cares. I'm good for it). Your loan repayment will be 2,875,000 aUEC and will be waiting for an investor to come along

**!loan fund** - Person A has requested a loan of 2.5 million credits and will pay back with 15% interest that's pretty enticing. Loan fund will prompt you to accept that loan and put you on as the payee for that loan. You will then transfer the loan and can track payments

**!loan fund bank** - Oh your org coffers are overflowing and want some trickle down economics, a bit of giving back to your community? (at least appear that way while also making profits for the org). a banker can user this command to pay from the bank. Then that banker would transfer the funds from the bank.  It's up to your org to either fund through the bank or from individual benefactors.

**!loan view** will display an embed of your outstanding loans. These may be loans awaiting funding or loans that have been funded and waiting for payment

![Imgur](https://i.imgur.com/SdLXY9P.png)

**!loan pay** Once you've earned those sweet sweet credits, it's time to pay up sucka! **make sure your loan funder is online** The prompts will ask you how much you want to repay then ask the loan funder to confirm they have received payment: confirm, or yes. Once you are done it will clean up the messages and display the remaining balance 

![Imgur](https://i.imgur.com/qEo7AY6.png)

**!loan complete** Once you have repaid your loan and are now destitute again you can complete the loan. This will clear up the transactions and you are now free and clear...to make another loan most likely. It's a dog eat dog world out there.

![Imgur](https://i.imgur.com/x6HY2xj.png)

## New Functionality
###Rescue - new in 3.15** 
New in patch 3.15 is the downed state where you will lose physicalized inventory if you give up, or your time runs out and you will respawn at a hospital. Don't worry we've got you covered with **Rescue dispathes**!

**!rescue** - once you are in a downed state and no one from your org can come get you, and everyone is too busy trolling in global chat to answer you? Well there have been players living for this very moment! Head to you discord and run this command. You will be prompted for your RSI handle, your location and any other pertinent information. Then your request will be put out to subscribed medical organizations. 

Only 1 person can accept your rescue request - Once this happens you will be each be sent a DM with the others information and they can join your session and come to your aid. You will also be prompted to join their discord in a specific channel and a specific role. Once they assist you feel free to leave that server until you need their aid again.

**Are you an org that has a medical branch?!**
**!subscribe medical** - this will put you on the list to receive rescue request. FYI, this is a round robin, each org will have two minutes to respond, if noone from your org responds the request will be delete from your server and given to the next. 