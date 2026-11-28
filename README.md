to remember stuff like configs, aliases, reasonings and my own guidelines. readme doens't need structure for now.

aliases
	yz and zd because i like two-letter commands like ls and cd and they match the names and cd≈zd
	TODO : alias ex=exit ... but there's a conflict with "Ex mode" so have to unbind that first
git flow 
	"since there are many ways to do it here is how i like it."

	git branch -a ... to view all branches
	git switch -c <branch_name> ... to create and switch to new branch
	git branch -d/D <branch_name> ... to delete branch

micro

yazi

gitconfig
	TODO : change to ssh key instead of https after doing ssh bandit (and learning)

key binds for hyper
q - shrinq window
e - enlarge window
w - window up
s - window down
a - window left
d - window right
r - restore window
n - next display
m - maximize window

f - finder
g - go to (file)
t - terminal
y - spotifY
c - code
v - vibe code
b - browser
p - photo editor
å - åtodesk fusion
ä - bämbu studio
h - “hello" (discord, teams)
‘ - dismiss notifications

i - up
j - left
k - down
l - left
u - page Up
o - page dOwn

tab - ctrl + tab
§ - ctrl + shift + tab
enter - caps lock toggle (instant)

launchagents
	com.bix.capslockdelay kills macOS's built-in caps lock delay (hidutil CapsLockDelayOverride=0, resets on reboot so it runs at login)
	copied not symlinked since launchd can be picky about symlinks. install:
	cp launchagents/*.plist ~/Library/LaunchAgents/ && launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.bix.capslockdelay.plist
