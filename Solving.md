Logging In
==========
The login screen contains the following fields:
* Team Password (required): You should get this from wherever you got the URL for the blackboard site, whether that was
  a classroom blackboard/whiteboard, a Discord channel, or a mailing list.
* Nickname (required): This can be up to 20 characters. Please note that you should use the same username each time you log in.
* Real Name (optional): If you don't set this, your nickname will be shown with your chat messages instead.
* Email Address (optional): This is used only to look up your [Gravatar](https://en.gravatar.com/). If you have one and
  want to use it, enter the address of your wordpress.com account here. If you want to make one, go there and create your
  account. If you don't care, a geometric "Wavatar" will be generated based on your nickname and the domain of the hunt
  site.
  
Individual accounts don't have their own passwords. Everyone is working on the same team, so you are trusted not to
impersonate one another. Similarly, once someone has the team password they can make all the accounts they want, so
someone can't be banned for misbehaving other than by changing the team password and deleting everyone's continuation
tokens from the database.

Favorites
=========
At the top of the blackboard is a dropdown containing a list of mechanics. A summary of the meaning of each can be found [here](./Mechanics). Selecting one or more will cause puzzles which are marked as involving those mechanics to appear in a special "Favorite Puzzles" section above all other rounds. Regardless of its mechanics, you can make a specific puzzle show up in that section by clicking the heart either in its grid row or on its puzzle info panel. If you enable notifications, you can be notified when a puzzle has one or more mechanics you have marked as your favorites, so you don't miss it.

Notifications
=============
You can opt into desktop notifications by clicking the "Enable Notifications" button at the top of the blackboard. This
will trigger the browser's notification permission dialog. Once you've enabled notifications, you can choose which types
of events you wish to receive notifications for:
* Announcements: General messages for everyone. Enabled by default.
* Answers: A puzzle was correctly answered. The answer will be included in the message. Enabled by default. Clicking this notification will take you to the puzzle page.
* Callins: Someone is requesting an answer be called in for a puzzle. The answer will be included in the message. Disabled by default. Clicking this notification will take you to the call-ins page.
* New Puzzles: A puzzle was unlocked. Disabled by default. Clicking this notification will take you to the puzzle page.
* Stuck Puzzles: A puzzle was marked as stuck. Disabled by default. Clicking this notification will take you to the puzzle page.
* Favorite Mechanics: A puzzle had a mechanic you marked as one of your favorites added to it. Enabled by default, but only effective if you select at least one favorite mechanic. Clicking this notification will take you to its puzzle page.

Main Chat
=========
The header on almost every page includes a mini summary of the main chat room. The "more" link will expand that room to
fill your window; there is also a link to pop out the chat, which may be preferable if you have a large enough screen. The
dialogue icon in the Blackboard breadcrumb will also take you to the main chat room. If you're not sure what you should be
doing, this is a good place to ask.

Shut up, Bot!
-------------
The bot has some just-for-fun plugins installed, like a meme generator. If you would rather not see these messages, the
blue display options box, next to the favorites and notifications options on the top blackboard page and in the header on
other pages, contains a `Mute Bot Tomfoolery` option that will hide these.

Other tips
----------
- You can hide solved metas (which keeps the page tidy) from the dropdown menu on the main page.
- Compact Mode will hide some of the meta information (useful if there are puzzles feeding multiple metas
- Hide Old Presence will remove some of the joining/leaving spam

The Puzzle Page
===============
The default view for every puzzle is three panes: a Google Spreadsheet on the left, some puzzle info on the top right,
and the chatroom on the bottom right. You can resize the panes; your changes will be remembered. Icons in the Breadcrumb
entry for the puzzle in the header let you change the view--you can switch to a Google Doc or the puzzle on the left, make
the chat full height and move the puzzle info to the left, or make the chat take up the whole window. The breadcrumbs also
include any metapuzzles your current puzzle feeds into directly or indirectly, and the top level blackboard.

Solving
-------
Prefer to use the spreadsheet for data entry and solving. The spreadsheet is created from a template that includes a tab
with a grid and a tab with some useful formulas--for example, converting between numbers and letters, and stripping
special characters from a string. If several people want to work on a puzzle offline, leave a chat message so remote
people know what's going on. Click the star on a message to save it. Please try and use the blackboard chat for text chat on a puzzle, but do feel free to use discord for voice if you want.

Tags
----
Puzzles support tags, which are an arbitrary key-value store. Some keys are meaningful:
* Answer: **Don't set this directly.** See "Answering" below.
* Link: The URL of the puzzle on the hunt site.
* Status: Your current progress. This is displayed on the blackboard. If it starts with "Stuck", a call for help will be
  printed in the main chat room and the puzzle will be shaded yellow in the main table and in the status grid.
* Color: Affects the background color of the puzzle info, and for metas, in the blackboard table. Supports any css color
  name or format.
* Cares About: For metapuzzles, a comma-separated list of tag names. The values of these tags for puzzles that feed into
  this meta will be displayed in extra columns of the table in the puzzle info pane.
* Meta *: For metapuzzles, if there is something about the answers to the puzzles that feed into a meta--for example,
  their answers are the names of Barbie's friends and family--you can set it any tag that starts with the word "meta" and
  it will be displayed alongside the tags of all puzzles that feed into the meta on their puzzle pages.

Other tags show up in the main blackboard table and the puzzle info pane, and can be used to remember and communicate
structured info. For example, you could set "theme" to "baseball" so that a baseball fan looking for a puzzle to work on will be drawn to this puzzle.

There is a dialog for setting the status tag to "stuck" that includes information about how you're stuck. For most tags,
you will set them using the chat bot. For example, say `bot set theme to baseball` in the puzzle's chat room.

Mechanics
---------

There is a dropdown menu in the puzzle info panel labeled `Mechanics` containing some recurring mechanics, listed [here](./Mechanics). If you find a puzzle has one of these mechanics, check it in the dropdown so that your team members who like puzzles with those mechanics can be notified that their skills are required.

Answering
---------
**Our team's precise method for answering in MIT hunt is tbd, but please use the call-in queue on blackboard (below). For non-MIT hunts you should then feel free to enter the answer through the puzzle website. It is important you enter the answer on blackboard so that we can track guesses/answers there**

Even though every puzzle page has a link to enter an answer on it, don't enter answers yourself. HQ calls back to confirm
answers, and whoever is answering the phone needs to know that a callback is coming. Also, HQ may slow the speed of
callbacks if the team is calling in too many wrong answers to discourage blind guessing. Instead use the call-in queue:
`bot call in answer` in the puzzle's chat room. Whoever is oncall will enter the answer and mark your attempt as correct
or not. This also lets them know when they need to check for new puzzles to input. You can mark that an answer was
provided (e.g. because you were given it following a creative exercise) or a backsolve by appending the word "provided" or
"backsolved" to the bot command. If a puzzle answer ends with one of those words, quote the whole answer.

Sometimes a puzzle generates a phrase which you have to call in which is not the answer. Often this describes some kind of creative task which must be completed, but it can also be used when HQ needs to deliver some physical artifact, and they want to do so when you are ready to receive it, and not the moment you unlock the puzzle. For this type of call-in, use the command `bot request interaction message`. Recent hunts have provided a separate form for this type of call-in, and this ensures the on-call knows to enter it in that box. Also, when it is accepted, they will not accidentally set the answer to the puzzle to the given string, and they can enter any response directly from the call-ins page.

If you need to interact with HQ for any other reason, such as reporting a mistake, telling them you're stuck for reasons beyond your control, or requesting that hint points be spent, use the command `bot tell hq message`.

If you expect HQ to call the current on-call for some reason that doesn't require the on-call to take any action, you can add a no-op entry to the queue with the command `bot expect callback reason`. For example, if the creative task told you to upload a video to a dropbox link, you may do that yourself (instead of requiring the on-call to download a large video, then upload it), then use this call-in type to tell the on-call that you have done so and HQ will be calling about it.

There is also a dialog that creates call-ins of all four types.