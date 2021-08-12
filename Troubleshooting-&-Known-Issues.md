[xCore](https://github.com/x42protocol/xCore/wiki) has some minor known issues, and here you can find a step by step of how to get around most errors.

The tag WIN is for Windows systems, TUX is for Linux systems.

Root Folder for WIN systems: %appdata%, you will see three x42 related folders here, Blockcore, xServer and xServerData.

Root Folder for TUX systems: ., you will see three x42 related folders here, .Blockcore, .xServer and .xServerData.

If you see the tag [WIN/TUX] these are fixes applicable to both systems.



a. The wallet is not properly syncing, stops the syncing process or doesn't have full connections:

01. [WIN/TUX] Restart your wallet.

If that didn't work:

02. [WIN] (Optional but highly recommended) Make sure your PCs clock is properly synced, we highly advise users to install this [software](https://www.timesynctool.com/): https://www.timesynctool.com/
03. [WIN/TUX] Close your xCore software, make sure all x42 and blockcore related processes are not running. Navigate to /Blockcore/x42/x42Main.
04. [WIN/TUX] Navigate to /Blockcore/x42/x42Main/ and delete the txdb folder.
05. [WIN/TUX] (For connection issues) Delete peers.json.

If the wallet is still not working properly:


05. [WIN/TUX] Reboot your PC/VPS.


b. xCore fails to register an xServer:
01. Withdraw your delegated funds from the 'Cold Staking' interface in your wallet.
02. Register it again.


c. xCore shows zero balance for an old wallet:
01. Hover over your syncronization icon on your xCore wallet.
02. If it is anywhere below the current block height of the network wait for it to fully sync. 

(Block height can be checked on our [explorer](http://explorer.x42.tech/) and on your local [logs](http://localhost:42220/logs))


d. xCore gets stuck on loading and never opens:
01. Close xCore
02. Navigate to /Blockcore/x42/x42Main/ and cut all your wallets files from there into another safe folder.
03. Reopen xCore, after it is fully syncronized you can paste your wallet files back on the correct folder.
04. (Optional) If xCore is still stuck on loading delete every file in that folder, that will trigger a blockchain resync.


e. If all else fails:

01. [WIN/TUX] Reboot your PC/VPS.
02. [WIN/TUX] Make sure all x42 and blockcore related processes are not running.
03. [WIN/TUX] Safely backup the x42ServerMain.wallet.json.
04. [WIN/TUX] Delete the entirety of the /Blockcore/x42/x42Test folder, this will trigger a full resync of the blockchain, this may take several hours.


For more additional information and advanced help head to our discord #xserver-support channel that can be found [here](https://discord.gg/jZFR9Ce).