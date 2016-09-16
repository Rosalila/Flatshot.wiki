So far Flatshot is on closed beta at Steam. If you are reading this, you might have Flatshot enabled via a Steam Beta key.

#If you find a bug...

Please go to [Flatshot's issues](https://github.com/Rosalila/Flatshot/issues).
If the bug has not been added yet, please add it yourself.
When adding an issue please add as much details as you can such as:

* What did you do just before triggering the bug
* Your operating system
* Your hardware specs
* Is the bug ocasional or persistent?
* etc...

##If the bug causes a game crash...

Please go inmediatly after the crash to '[STEAM PATH]/steamapps/common/Flatshot/' and find a file named `log`.
Then upload that file somewhere (pastebin, dropbox etc...) and attach it to the issue.
Everytime the game is run a new `log` file is generated and the previous one discarded.

#Things to test

* Unlocking an achievement when the games was run for the first time
* Unlocking an achievement when the first game was won
* Replay and score upload when the game was won
* Leaderboard visualization and navigation (top 3, nearest 3, friends)
* Watch replays from other players
* Gamepad support
* Tutorial mode

#Things that I (Turupawn) want to do (any kind of help is always welcome)

* Menus and notification polishment and flashy stuff
  * Notification ease animation
  * Graphics feedback on winning/losing a game
* Solve the [issues](github.com/Rosalila/Flatshot/issues)
* Optimize stuff so the game requires less CPU/GPU (I don't care about ram and disk)
  * Might checkout the hitbox collision process
  * Might checkout the rendering process
* Launch another beta testing and gatter more bugs to fix
* If there aren't much bugs, focus on gameplay: Polish and/or make new stages and general balance
  * I don't like the fact that the parry should always be used on the early game to get a better score
  * Probably make more stages
* Re open the sfx core and look for things that can be improved (and probably remade)
* Re open the music core and look for thinks that can be improved
* Give "Full support" to steam controller :rolling eyes:
  * Display steam buttons in game
  * Use the api
  * Make a default controller setup
  * Etc...
* Implement Steam DRM stuff :rolling eyes: