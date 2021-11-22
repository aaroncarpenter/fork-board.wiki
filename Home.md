Welcome to ForkBoard!  Do you farm Chia and multiple forks and are looking for an easier way to keep track of all of your wallet balances.  Do you have a hard time keeping track of when you can claim your 7/8 fork rewards?  If so, you need ForkBoard!

***

It's is a simple, lightweight dashboard application that enables you to monitor the wallet balances of Chia and any other forks currently supported by AllTheBlocks.NET (ATB).  The app is written in ElectronJS with UI built on jQuery and Bootstrap so it's compatible with Windows, Linux and MacOS.  It also has a very low memory footprint (MUCH less it takes to use Chrome to check your wallet balance on the ATB site) so it's "friendly" to memory constrained systems.

We utilize a simple Bootstrap card layout to aggregate wallet balances at the coin level to display Total Coins, balance change in the last 24 hrs and USD (where available from XCHForks.com).  If that wasn't enough, with one click, the cards switch from showing the wallet balance to showing the number of coins that are currently available to be recovered for each fork.  One more click opens a window to the ATB NFT Recovery page where you are able to start the recovery process.  Easy peasy!

***

How to get it .....
* For Windows users, download the latest EXE release version from Github.  All required software packages are included in the EXE so just install and GO.  
* For MacOS users, download the latest DMG release version from Github.  All required software packages are included in the DMG so just install and GO.  
* For Ubuntu users, download the latest DEB release version from Github.  All required software packages are included in the DMG so just install and GO.  When first opening the app, if the loading spinner stays on the screen, you may need to grant you user permissions to the /usr/lib/forkboard directory.
`sudo chmod -R a+rwx /usr/lib/forkboard/`  
* For Arch Linux, Sparklyballs created a PKGBUILD script to build the tool from the source.  Find it here (https://github.com/sparklyballs/fork-board/blob/master/PKGBUILD).
* For other flavors of Linux, use NPM and electron-packager to build it from the source code.

After installation, visit the [Usage](https://github.com/aaroncarpenter/fork-board/wiki/Usage) page to get started.

***

Shout out to SpaceFarmers.IO for their support.  If any of you are looking for a Chia Farming Pool to join, look no further.  Special thanks to PhillWalker, Vleesbanaan and AJ for their feedback, suggestions and thorough testing of the pre-release versions.

> I must say, the ForkBoard so far is one of my top 5 screens I check now in terms of frequency per day.  I am addicted! :)   -Vleesbanaan

***

[[/images/dashboard_main_dark.png|Main Dashboard - Dark Theme]]
[[/images/dashboard_main_light.png|Main Dashboard - Light Theme]]