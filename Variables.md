Below you will find all of the Variables that can be used in SacDeck. They can be used in  **most** text boxes you can see.

* [Global](https://github.com/Sabuto/SacDeck/wiki/Variables#global)
* [Obs Events](https://github.com/Sabuto/SacDeck/wiki/Variables#obs)
* [Obs Events](https://github.com/Sabuto/SacDeck/wiki/Variables#twitch)

# Global

* `£dayoftheweek` = Returns the current day

* `£datetime` = the current date & time (EX: 10/7/2021 1:45 PM)

* `£dateyear` = The current year (EX: 2021)

* `£datemonth` = The current month (EX: 10)

* `£dateday` = The current day (EX: 07)

* `£date` = The current date (EX: 10/7/2021)

* `£timedigits` = The current time in military format with digits only (EX: 1345)

* `£timehour` = The current hour (EX: 01)

* `£timeminute` = The current minute (EX: 45)

* `£time` = The current time (EX: 1:45 PM)

* `£linebreak` = A new line

* `£streamcurrentscene` = Current Obs Scene (If connected to obs)

# Obs

### Change Scene

* `£scenename` = the scene that was switched to

### On Media Paused | On Media Started | On Media Stopped

* `£sourcename` = the name of the source

* `£sourcekind` = the kind of source (EX: video_mpeg)

# Twitch

### Subscription

* `£message` = the message the user entered on sub

* `£userplanname` = the plan name the user used to subscribe to

* `£usersubtier` = the tier the user subscribed to

### Gifted Subscription

* `£subgiftedammount` = the ammount of subs gifted

* `£subgiftedlifetimeammount` = the total ammount of subs gifted to from the user

* `£usersubtier` = the tier of the gifted subs

* `£isannonymous` = whether or not the gifted subs is anonymous

* `£usersubplanname` = the plan name of the gifted subs

* `£usersubmonthsgifted` = how many months the gifted sub is for

### Channel Point Redemption

* `£rewardname` = the name of the reward on twitch

* `£rewardscost` = the ammount the reward cost

* `£message` = the user message from the reward if it exists

### Bits

* `£bitsamount` = the ammount of the bits given

* `£bitslifetimeamount` = the total ammount of bits the user has given to the channel

* `£messagenocheeremotes` = plain text message from the user

* `£message` = plain text message with cheermotes included

### Subscription

* `£message` = a message from the user

* `£usersubmonths` = the ammount of months the user has subscribed for

* `£userplanname` = the name of the plan being subscribed to

* `£usersubtier` = the tier number of the subscription

* `£userstreak` = if they are on a streak it will display how many months for