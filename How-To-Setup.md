# How to setup Server Essentials on your server.

Server Essentials is a very easy add on to install onto your server, it makes it's own config file automatically if it already doesn't exist.

Here's what the config file will look like as of Version 1.1.0

true = enable

false = disable

***

-- ServerEssentials -- 

enabled = true

buildnumber = "v1.1.0"

build = "User"

-- SPLIT CONFIG --

-- AutoWarn -- 

enabled = true

racialslurs = {'ban '} <This is where you would put all the words you want people to be automatically warned for>

warnenabled = true <I just added this option just for the more customization same as above just put false to disable>

warnreason = "Please do not use racial slurs in chat." <You can configure the warn reason here>

timetowarn = 5 <This is how long until the person is warned>

muteenabled = false <If you want the person automatically muted after saying one of the words in the list above just put true>

timetounmuteawarn = 30 <This is how long the mute will stay only use seconds or it'll not work>

-- SPLIT CONFIG --

-- AntiAdminSpam-- 

enabled = true

AdminSpamID = 5

amounttokick = 5

stopantiadminspam = {'superadmin','admin','operator'}

-- SPLIT CONFIG --

-- AutoMute --

enabled = true

bannedwords = {'FUCK ME','fight me','fuck me'}

printtoplayer = true <This will print the how long the player is muted to the player>

printtoadmins = true <This will print to the admins how long the player is muted>

mutelength = 30 <This is how long the player is going to be muted in seconds>

-- SPLIT CONFIG --

-- PsaySpy --

enabled = true

alertwords = {'kos','defib','KOS','k0s','kill',}

warnenabled = true

warntimeramount = 20

psayseeenabled = false <Leave this false for now since it's still a work in progress>

warnreasonpsayspy = 'please refrain from ghosting' <This is the warn reason if a player is caught using a alertword in a psay>

-- SPLIT CONFIG --

-- AntiChatSpam --

enabled = true

hudprintenable = true

asaytoadminacs = true

AdmoonID = 5

amounttomute = 5

timetounmute = 60

-- SPLIT CONFIG --

-- TopDonator --

enabled = true

topdonatorplayer = 'PlayerName'

-- SPLIT CONFIG --

***