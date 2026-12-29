# MacOS-Disable-Solarium
Disable Solarium Or Liquid Glass On Mac!

Go To Terminal & Type
sudo mkdir -p /Library/Preferences/FeatureFlags/Domain
sudo defaults write /Library/Preferences/FeatureFlags/Domain/SwiftUI.plist Solarium -dict Enabled -bool false

Then

defaults write -g NSAlertGlassSolariumEnabled -bool false

Restart Your Mac
Liquid Glass Will Disabled
Bugs: Dock & Somethings On Menu Bar Might Be Transprency & Apps & Siri Will Die
You Get The Old UI
How It Works?
Creates The Deleted Path On /Library/Preferences/
Applyes Changes On The New Path Done!

Now How I Get Old Battery Icon?
Go to https://github.com/eliyaabouei-cloud/classic-battery/releases/latest
Follow The Steps D0ne
It Will Fix The Battery Transprency

The Very Bad Question BRO HOW TO FIX APPS thats tooo easy
go to https://www.icloud.com/shortcuts/4cd73858143b470ab1ed87e915d1488a
and download it then click file and add to dock done
if you want enable just a part of liquid glass do
defaults write com.apple.<Your-Bundleid-of-the-part> com.apple.SwiftUI.DisableSolarium -bool NO
instead of <Your-Bundleid-of-the-part> put the bundle id 
if you want renable it instead of NO change YES
