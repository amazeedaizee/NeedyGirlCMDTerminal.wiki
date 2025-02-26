This page will go over some ALL of the commands supported in the mod, save for the `help` command. It will also go over some extra info that the `help` command might not include. Think of this as a more in-depth version of the `help` command. A terminal can really only do so much.

## `action`

```
ACTION | A
```

Does an action based on the shortcuts on the left of the desktop. 
Cannot be used during the Login/Caution scene or when choosing a zip file.

-----------

```
> action {ideas | ideas | hints | hint}
```

Shows all actions that contains an idea for a stream in the terminal.

----

```
> action {stream | 1 | s}
```

Opens the Stream window (to choose what to stream). Can only be done at night.
Can also play specific streams or actions based on the current ending (if applicable)

>[!help]- Which endings?
> - There Are No Angels
> - Welcome To My Religion
> - Internet Runaway Angel: Be Invoked

-----------

```
> action {stream | 1 | s} list
```

Lists any available ideas to stream in the terminal.

-----------

```
> action {stream | 1 | s} <stream topic> 
```

Plays the requested stream. Can only be done at night.
Can only do streams that are unlocked and have not been done already. 

```
<stream topic>: {chatandchill | chat | c | 1}
                {letsplay | game | g | 2}
                {nerdtalk | nerd | n | 3}
                {conspiracytheories | conspiracy | y | 4}
                {netlore | l | 5}
                {asmr | a | 6}
                {sexystream | sexy | x | 7}
                {angelexplains | explains | e | 8}
                {kangeltriesstuff | stuff | s | 9}
                {breakdown | break | b | 10}
                {sponsorships | sponsor | ad | p | 11}
                {milestone | internetangel | angel | i | 12}
```

-------

```
> action <parent action>
```

Opens the specified `<parent action>` window.

```
<parent action>: {hangout | h | 2}
                 {sleep | z | 3}
                 {medication | drugs | m | d | 4}
                 {internet | i | 5}
                 {goout | o | 6} | o | 6>
```

-------

```
> action <parent action> <child action> [force | f]
```

Does the specified action. 

Use `[force | f]` to do the action without the prompt to skip stream (if applicable)

```
<parent action>                   <child action>

{hangout | h | 2}:                {game | g |1}
                                  {ame | a | 2}
                                  {sex | s | x | 3}

{sleep | z | 3}:                  {dusk | d | 1}
                                  {night | n | 2}
                                  {tomorrow | t | 3} 

{medication | drugs | m | d | 4}: {depaz | d | 1}
                                  {depazx | dx | 1x} * x is overdosing
                                  {dylsem | b | 2}
                                  {dylsemx | bx | 2x} * x is overdosing
                                  {ambien | a | 3}
                                  {grass | weed | g | w | 4}
                                  {paper | lsd | p | l | 5}

{internet | i | 5}:               {tweeter | poketter | t | p | 1}
                                  {search | s | 2}
                                  {video | v | 3}
                                  {anon | st | a | k | 4}
                                  {dinder | d | 5}

{goout | o | 6}:                  hospital
                                  kichigoji
                                  {hikarigaokapark | park}
                                  ikebukuro
                                  nakano
                                  shimokitazawa
                                  shinjuku
                                  ueno
                                  harajuku
                                  ichigaya
                                  jinbocho
                                  shibuya
                                  akihabara
                                  asakusa
                                  {gisneyland | disney}
                                  toyosu
                                  ????????????
```

> [!example]
> ```
>> action {internet | i | 5} {anon | st | a | k | 4} [force | f]
>```

## `caution`

```
CAUTION
```

Does specific commands related to the Caution Screen. Only applies at the
Caution Screen while in the Login/Caution Scene.

```
> caution {ok | yes | Y}
```

Continues to the Login Screen.

-----

```
> caution {cancel | no | N}
```

Quits the game.

## `cut`

```
CUT
```

Does an action related to Self-Destruct. Only applies when the Self-Destruct
window can be interacted with.

-----

```
> cut
```

Places a mark in the Self-Destruct window.

## `debug`

```
DEBUG
```

Does specific commands depending on its arguments and the game's current scene.
Only applies if the game is currently in Debug Mode.

>[!important]
>**Only applies if the game is currently in Debug Mode.** Yes, I am saying this again for emphasis.

----
### Login/Caution Scene

```
> debug
```

Loads the Test Scene.

----
### Normal Scene

```
> debug
```

Opens the Task Manager For Debug window, where stats can be edited.

----

```
> debug set <stat> <number>
```

Sets a specific stat to the number written.
If number is above stat max, it will be automatically set to stat max.
If number is below 0, it will be automatically set to 0.
(Stat max is exclusive to each stat.)

```
<stat>: [followers, f]                     max: 9999999
        [stress, s]                     max: 100 or 120
        [love, affection, l, a]         max: 100 or 120
        [darkness, dark, d]                    max: 100
        [day]                                   max: 30
        [sex]                                   max: 30
        [streamlevel]                            max: 5
```

---
### Test Scene


```
> debug play <event>
```

Plays an `<event>` from the Event Dropdown List.

----

```
> debug speed <number>
```

Sets the game speed to the number written. Number must be between 0.1 to 20.

------------------------------------------------------------------------------------

```
> debug {webcam | ame} <animation>
```

Sets the animation in the webcam to the specific `<animation>`.

NOTE: `<animation>` does not check if an animation key is valid. Use at your own risk.

------------------------------------------------------------------------------------

```
> debug set <stat> <number>
```
	
Sets a specific stat to the number written.
If number is above stat max, it will be automatically set to stat max.
If number is below 0, it will be automatically set to 0.
(Stat max is exclusive to each stat.)

```
<stat>: [followers, f]                     max: 9999999
        [stress, s]                     max: 100 or 120
        [love, affection, l, a]         max: 100 or 120
        [darkness, dark, d]                    max: 100
        [day]                                   max: 30
        [sex]                                   max: 30
        [streamlevel]                            max: 5
```

## `ending`

```
ENDING | END
```

Does commands related to endings.

----

```
> ending
```

This command changes depending on if the ending dialog or the ending blue screen is 
open or not. Does not work otherwise.

**If Ending Dialog Is Open**

Clicks on the OK button for the Ending Dialog.

**If Blue Screen Is Active**

Exits out of the Blue Screen and into either the Choose Zip scene or the 
Login/Caution scene based on zip completion. This can also be exited by just entering
an empty command. (pressing Enter/Return without typing anything)

------------------------------------------------------------------------------------

```
> ending {info | i}
```

Shows ending name and description for the current ending in the terminal.

------------------------------------------------------------------------------------

> ending {list | l}

Shows all ending names and ending completion in the terminal. 
(O for Complete, X otherwise)

## `info`

```
INFO | I
```

Does a command related to showing game stats.

---

```
> info
```

Shows current stats such as the current day. It will also show some stats that are 
not as obvious like the current amount of \*\*\*.

If applicable will also open up the Task Manager Window.

## `jine`


```
JINE | J: 
```

Does specific commands related to the Jine window.

---

```
> jine 
```

Opens the Jine window if its not open.

------------------------------------------------------------------------------------

```
> jine <window state>
```

Sets the `<window state>` of the Jine window. This command is disabled for 
specific endings.

```
<window state>: {minimize | min | -}
                {maximize | max | +}
                {close | x}
```

------------------------------------------------------------------------------------

```
> jine <scroll position>
```

Sets the `<scroll position>` of the Jine window.

```
<scroll position>: scrolltop
                   scrollup
                   scrolldown
                   scrollbottom
```

------------------------------------------------------------------------------------

```
> jine {sticker | s} <sticker>
```

Sends a sticker in Jine based on the selected `<sticker>`.
`<sticker>` parameter only accepts numbers, as it chooses based on sticker 
position, from left to right.

```
<sticker>: 1-8 (min/max inclusive)
```

------------------------------------------------------------------------------------

```
> jine {message | msg | m} <message>
```

Sends a custom `<message>` in Jine. Only applies if the message box in Jine is active.

`<message>` can be anything within the character limits of the terminal.

------------------------------------------------------------------------------------

```
> jine {choose | c} <option number>
```

Chooses an active option in Jine. Only applies if any option in Jine is active.
`<option number>` parameter is based on the option position, from top to bottom.

```
<option number>: 1-(max amount of options) (min/max inclusive)
```

------------------------------------------------------------------------------------

```
> jine {read | r} <message kind>
```

Shows a Jine message in the terminal.

```
<message kind>: last
                first
                last ame
                first ame
                {last p | last p-chan}
                {first p | first p-chan}
                1-(total number of messages) (min/max inclusive)
```

------------------------------------------------------------------------------------

```
> jine history count
```

Shows the count for all messages in the message history in Jine.

## `load`

```
LOAD
```

Does specific commands that involves loading a specific day. Some commands work 
differently depending on the current scene.

---
### Login/Caution Scene

```
> load <data number> <day number>
```

Loads a specific save in a specific day. Only applies when a data save has not been chosen yet.

```
<data number>: 1-3  (min/max inclusive)
<day number>:  1-30 (min/max inclusive)
```

------------------------------------------------------------------------------------

```
> load <data number>
```

Loads a specific data save with the dropdown of available days.
Only applies when a data save has not been chosen yet.

```
<data number>: 1-3  (min/max inclusive)
```

------------------------------------------------------------------------------------

```
> load <day number>
```

Loads a specific data save with the dropdown of available days.
Only applies when a data save has been chosen.

```
<day number>: 1-3  (min/max inclusive)
```

---
### Normal Scene

```
> load 
```

Opens the Load window.

------------------------------------------------------------------------------------

```
> load <window state>
```
	
Sets the `<window state>` of the Load window.

```
<window state>: {minimize | min | -}
                {maximize | max | +}
                {close | x}
```

------------------------------------------------------------------------------------

```
> load <data number> <day number>
```

Loads a specific day. Only applies while the taskbar is interactable.

```
<data number>: 1-3  (min/max inclusive)
<day number>:  1-30 (min/max inclusive)
```

## `login`

```
LOGIN
```

Logs into MeTube. Does not require a webpage to be open.

---

```
> login <password>
```

Tries to log into MeTube based on the specified `<password>`.

```
<password>: ??????????
```

## `notification`

```
NOTIFICATION | NOTIF | N
```

Does a command related to notifications.

---

```
> notification
```

Clicks on the last active notification on the bottom right.

Also exits the epiphany window when it is shown on the screen.

## `open`

```
OPEN
```

Does a command that involves opening an in-game text file from the game.

---

```
> open <filename>
```

Opens the selected file that matches `<filename>`. Case-sensitive.
File has to be an in-game text file.

## `options`

```
OPTIONS:
```

Does specific commands related to setting game options.

---

```
> options {language | lang | l} <language>
```

Sets the game language based on the specified `<language>`.
`<language>` is not case-sensitive.

```
<language>: {JP | Japanese}
            {EN | English}
            {CN | Mandarin | Chinese}
            {KO | Korean}
            {TW | Cantonese}
            {VN | Vietnamese}
            {FR | French}
            {IT | Italian}
            {GE | German}
            {SP | Spanish}
            {RU | Russiah}
```

------------------------------------------------------------------------------------

```
> options {music | bgm | m} <number>
```

Sets the current game music volume based on the specified `<number>`.

```
<number>: 0-100 (min/max inclusive)
```

------------------------------------------------------------------------------------

```
> options {sound | se | s} <number>
```

Sets the current game SFX (sound effects) volume based on the specified `<number>`.

```
<number>: 0-100 (min/max inclusive)
```

------------------------------------------------------------------------------------

```
> options {windowsize | window | w} <size>
```

Sets the current game window size based on the specified `<size>`.

```
<size>: {fullscreen}
        {windowedfullscreen | fullscreenwindowed}
        {windowed}
```

------------------------------------------------------------------------------------

```
> options 
```

Opens the Control Panel Window.

------------------------------------------------------------------------------------

```
> options <window state>
```
	
Sets the `<window state>` of the Control Panel window.

```
<window state>: {minimize | min | -}
                {maximize | max | +}
                {close | x}
```

## `picture`

```
PICTURE | PIC
```

Does a command related to opening pictures from My Pictures.

----

```
> picture {open | o} <picture id>
```

Opens a picture with the matching `<picture id>`. If the picture isn't available, 
a placeholder will be shown instead. Case-sensitive.

This can be used even if My Pictures isn't open.

------------------------------------------------------------------------------------

```
> picture
```

Opens the My Pictures window.

------------------------------------------------------------------------------------

```
> picture {back | b}
```

Goes back to the main folder view in the My Pictures window.

------------------------------------------------------------------------------------

```
> picture {goto | cd} <folder name>
```

Goes to the specified folder in the My Pictures Window. Case-sensitive.

------------------------------------------------------------------------------------

```
> picture <window state>
```
	
Sets the `<window state>` of the My Pictures window.

```
<window state>: {minimize | min | -}
                {maximize | max | +}
                {close | x}
```

## `read`


```
READ
```

Does a command that involves reading an in-game text file from the game.

---

```
> read <filename>
```

Reads text from the selected file that matches `<filename>`. Case-sensitive.
File has to be an in-game text file.

## `reload`

```
RELOAD
```

Does a command that involves reloading the current day.

---

```
> reload
```

Reloads the current day.

## `reset`

```
RESET | RESTART
```

Does a command that involves restarting the game.

---

```
> reset [force | f]
```

Resets the game back to the Login/Caution screen.

Including `[force | f]` will reset the game instantly, without opening a dialog box.

>[!note]
>This command will only work when the taskbar is interactable.

## `shutdown`

```
SHUTDOWN
```

Does a command that involves shutting down the game.

---

```
> shutdown [force | f]
```

Quits the game.

Including `[force | f]` will quit the game instantly, without opening a dialog box.

## `stream`

```
STREAM | S
```

Does specific commands related to the current playing stream or with using the current stream generator.

>[!note]
>THESE COMMANDS DO NOT INVOLVE CHOOSING AND THEN PLAYING A SPECIFIC STREAM.
>To choose a stream to play, see the action command for more.

### Login/Caution Scene

```
> stream
```

Opens the stream generator.

------------------------------------------------------------------------------------

```
> stream {add | a} <animation> <text>
```

Adds a new part to the stream with the requested animation key and text. 
Use ! if you want to leave the animation key empty.

```
<index number>: 1-(total amount of parts) (min/max inclusive)
```

>[!warning]
>`<animation>` does not check if an animation key is valid. Use at your own risk.

------------------------------------------------------------------------------------

```
> stream {edit | e} <index number> <animation> <text>
```

Edits a part of the stream with the requested index, animation key and text. 
Use ! if you want to leave the animation key empty.

```
<index number>: 1-(total amount of parts) (min/max inclusive)
```

>[!warning]
>`<animation>` does not check if an animation key is valid. Use at your own risk.

------------------------------------------------------------------------------------

```
> stream {delete | d} <index number>
```

Deletes a part of the stream with the specified index.

------------------------------------------------------------------------------------

```
> stream {speed | s} <number>
```

Sets the current stream speed to the specified number.

```
<number>: 1-3 (min/max inclusive)
```

------------------------------------------------------------------------------------

```
> stream {start | play | p}
```

Plays a part in the stream.

------------------------------------------------------------------------------------

```
> stream {replay}
```

Restarts the stream to the beginning.

------------------------------------------------------------------------------------

```
> stream {reset}
```

Resets the current stream.

------------------------------------------------------------------------------------

```
> stream {green | g}
````
`
Toggles the stream's green screen.

### Normal Scene

```
> stream {skip | x}
```

Skips the current playing stream entirely.

> [!note]
> This command only works if the skip button is visible.


------------------------------------------------------------------------------------

```
> stream {read | r}
```

Reads what's currently playing on the stream. If someone is currently talking,
it will wait until all dialogue is finished.

----

```
> stream {speed | s} <number>
```

Sets the current stream speed to the specified number.

> [!note]
> This command only works if the speed button is visible.

```
<number>: 1-3 (min/max inclusive)
```

------------------------------------------------------------------------------------

```
> stream {comment | c} <action> <comment>
```

Applies an `<action>` to the selected `<comment>` in the stream.

```
<action>: {select | s}
          {read | r}

          select | s
          ~~~~~~~~~~
          Does something to the selected comment depending on the comment:
          Super: Selects it to be read in-stream.
          Other: Deletes the comment.

          read | r
          ~~~~~~~~
          Shows the selected comment in the terminal.

<comment>: {super | s} 
           1-(current number of comments) (min/max inclusive)

           super | s
           ~~~~~~~~
           Selects the latest super chat.
```

## `tweeter`

```
TWEETER | POKETTER | P | J
```

Does specific commands related to the Tweeter window.

---

```
> tweeter 
```

Opens the Tweeter window if its not open.

------------------------------------------------------------------------------------

```
> tweeter <window state>
```

Sets the `<window state>` of the Tweeter window. This command is disabled for 
specific endings.

```
<window state>: {minimize | min | -}
                {maximize | max | +}
                {close | x}
```

------------------------------------------------------------------------------------

```
> tweeter <scroll position>
```

Sets the `<scroll position>` of the Tweeter window.

```
<scroll position>: scrolltop
                   scrollup
                   scrolldown
                   scrollbottom
```

------------------------------------------------------------------------------------

```
> tweeter {read | r} <message kind>
```

Shows a tweet in the terminal.

```
<message kind>: last
                first
                last ame
                first ame
                last kangel
                first kangel
                1-(total number of tweets) (min/max inclusive)
```
                
------------------------------------------------------------------------------------

```
> tweeter history count
```

Shows the count for all tweets in the tweet history in Tweeter.

------------------------------------------------------------------------------------

```
> tweeter {follow | f} <user>
```

Follows or sends a follow request to a `<user>` on Tweeter. 
Can only be done if a specific window on Tweeter is active.

`<user>` is case-sensitive.

## `unzip`

```
UNZIP
```

Does a command related to unzipping a zip in the Choose Zip Scene.

----

```
> unzip <number>
```

Unzips a specific zipped folder based on its zip `<number>`. Does not unzip zips that
are already unzipped.

```
<number>: 1-30 (min/max inclusive)
```

## `video`

```
VIDEO
```

Does a command that involves playing a video from the game.

---

```
> video
```

Plays a music video, only when specific conditions are met. 
Can only play while the Tweeter window is open.

## `webcam`

```
WEBCAM | AME
```

Does specific commands related to the Webcam.

---

```
> webcam
```

Places the Webcam as the active window.

------------------------------------------------------------------------------------

```
> webcam pat /number/
```

Headpats Ame. 

Including a `/number/` headpats her the specified number of times. 
`/number/` has to be above zero.

------------------------------------------------------------------------------------

```
> webcam random
```

Sets the current idle animation to a random one (dependent on current stats)

------------------------------------------------------------------------------------

```
> webcam <window state>
```
	
Sets the `<window state>` of the webcam.

```
<window state>: {minimize | min | -}
                {maximize | max | +}
                {close | x}
```

## `window`

```
WINDOW | W
```

Does specific commands related to windows.

---

```
> window toggleall
```

Either minimizes all windows if any are opened, or opens all windows.

------------------------------------------------------------------------------------

```
> window <selected window> <window state>
```

Sets the `<window state>` of the `<selected window>`.

```
<selected window>: {active | a}
                   {previous | prev | p}
                   {next | n}
                   1-(total number of windows) (min/max inclusive)

<window state> :   {minimize | min | -}
                   {maximize | max | +}
                   {close | x}
```

------------------------------------------------------------------------------------

```
> window <selected window> <scroll position>
```

Sets the `<scroll position>` of the `<selected window>`.

```
<selected window>: {active | a}
                   {previous | prev | p}
                   {next | n}
                   1-(total number of windows) (min/max inclusive)

<scroll position>: scrolltop
                   scrollup
                   scrolldown
                   scrollbottom
```
------------------------------------------------------------------------------------

```
> window <window to select> {ok | yes | Y}
```

Auto-clicks the "OK" button or similar in the `<selected window>`.

> [!note]
> Only works on specific windows.

```
<selected window>: {active | a}
                   {previous | prev | p}
                   {next | n}
                   1-(total number of windows) (min/max inclusive)
```

>[!question]- Which windows?
> - Control Panel 
> - Dinder 
> - Stream Select 
> - Social Media Followers 
> - Stream Window in Internet Runaway Angel 
> - Most windows that have an "Ok" Button or similar

------------------------------------------------------------------------------------

```
> window <window to select> {cancel | no | N}
```

Auto-clicks the "Cancel" button or similar in the `<selected window>`.

> [!note]
> Only works on specific windows.


```
<selected window>: {active | a}
                   {previous | prev | p}
                   {next | n}
                   1-(total number of windows) (min/max inclusive)
```

>[!question]- Which windows?
> - Control Panel 
> - Dinder 
> - Stream Select 
> - Most windows that have a "Cancel" Button or similar
