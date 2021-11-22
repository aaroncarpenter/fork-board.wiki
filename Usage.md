[Supported Coins](https://github.com/aaroncarpenter/fork-board/wiki/usage#supported-coins)

[Getting Started](https://github.com/aaroncarpenter/fork-board/wiki/usage#getting-started)

[NFT Recovery](https://github.com/aaroncarpenter/fork-board/wiki/usage#nft-recovery)

[Dashboard Features](https://github.com/aaroncarpenter/fork-board/wiki/usage#dashboard-features)

# Supported Coins
Due to our tight integration with AllTheBlocks.NET (ATB), ForkBoard retrieves all of it's coin configuration data directly from the ATB API.  The advantage of this approach, opposed to a static configuration, is that new coins/forks are automatically supported when they are added to the ATB site.  Just a quick restart of ForkBoard is all it takes to get support for the latest forks, unlike other wallet monitoring apps.  Serendipity!

# Getting Started
## Add a Wallet
The first step is to add your wallets into ForkBoard.  Click Add Wallet on the File menu to show the textbox where you can add your wallet addresses.  Addresses may be entered one at a time or all at once separated by a comma.  When complete, click the "Check" to the right to add the wallet address into the dashboard.  Click the "X" to cancel wallet entry and hide the text box.  If you try to enter the same wallet address or one that isn't currently supported a message will be displayed.

### Finding your wallet addresses
There are several ways to get your wallet addresses.  The best way I have found is to go to the Wallets page on the Chia/Fork GUI.  Look for incoming transactions and copy the unique values from the TO a column.  

Note, forks that give full rewards (chives, tad, cryptodoge, etc) are typically going to have one wallet address.  Other forks were you have to claim your 7/8 rewards are typically going to have 2 or more wallet addresses.

## Viewing Wallet Details
Clicking on any of the coin cards will display a model dialog listing the wallet addresses for the selected coin.  The wallet address and balance information is displayed in a "card" format similar to the main dashboard.

## Delete a Wallet Address
In some situations, you may want to remove a wallet address from the dashboard.  This is accomplished by clicking on the particular coin card, finding the wallet address on the dialog and clicking the "X" on the upper right of the wallet address card.  After confirming the delete, the wallet address will dissappear from the dialog and the main dashboard will refresh to reflect the change when you close the dialog.  
If you want to remove a particular coin from the dashboard completely, simply click the coin card on the dashboard and then delete all of the wallet addresses listed on the dialog.  After closing the dialog, the coin card will dissappear from the dashboard.

# NFT Recovery
One of the cool features of ForkBoard is that it can display the number of recoverable coins for any of the coins that you have added into it.  Simply click the "Show Recoverable Balance" button at the top to show the recoverable coins instead.  The very first time you click this button, a text box will appear asking for your Launcher Id, which can be retrieved from the Pools page of the Chia GUI or from the CLI.  After entering the Id and clicking "Check", you should be able to click the "Show Recoverable Balance" button to see the recoverable balances.  The LauncherId is stored in a local configuration file so you only need to do this step once.  You can change the LauncherId by clicking Set Launcher Id on the File menu.

Due to limitations of the ATB API, it is currently not possible to recovery coins through the API.  Therefore, an "Open NFT Recovery Site" button appears when viewing the recoverable balances.  Clicking it will open the ATB NFT Recovery site.  Your launcherId will automatically be populated into the LauncherId field on the ATB site when it loads.  Then, just follow the instructions on their site.
## Multiple LauncherIds
For those users with multiple launcherIds, they can be entered into the Set Launcher Ids text box using a comma separated format.  If multiple are entered, you can switch between them by mousing over the LauncherId shown at the top of the Recovery Dashboard.  When the mouse hovers on the button, a dropdown will appear that shows the list of launcherIds.  Selecting an item from the list will retrieve the recoverable balances for that launcherId from ATB.  When you are ready to recover, clicking the Open NFT Recovery Site button will prepopulate the launcherId on the ATB site with the launcherId you are currently viewing in the dashboard.

# Dashboard Features
## Display Themes
ForkBoard has dark-theme support.  Just click the icon in the upper right of the dashboard to switch between light and dark modes.  The selected theme is stored so the app will automatically go back to the previously selected theme if you restart the app.
## Card Sorting
The following sort orders are supported in ForkBoard
* None - This is the default sort order based on the order that the wallets were added into the app.
* USD
* Name
* Coins
## Balance Refresh
There is a small switch at the bottom-right of the screen that enables the dashboard to automatically refresh the balance information every 5 minutes.  The last refresh time is displayed below the switch.  Users can also manually refresh the balances by selecting Refresh from the File menu.
