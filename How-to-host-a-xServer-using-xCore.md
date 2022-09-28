With both [xCore](https://github.com/x42protocol/xCore/wiki/How-to-install-xCore) and [xServer](https://github.com/x42protocol/xServer/wiki/xServer-Setup-Guides) installed on different computers/VPS, configured and with their respective wallets created you can move to the next step, which is the creation of a new xServer.

_**Warning: Do not install and/or run both xCore and xServer clients on the same computer.**_

_**The x42 Protocol Core Development team highly advise that new xServer nodes should only be hosted on datacenters with a LINUX operational system and very stable wired network connections, do not host a server at home unless you know exactly what you are doing.**_

a. Open your xCore client. Most of the configuration is actually going to be done on xCore, so you will need to pay close attention to the process.

![setupxs1](https://user-images.githubusercontent.com/59352730/85188465-18813b00-b27d-11ea-84c6-bcc8f5313984.png)

b. Unlock it and click on the cog icon on the top right, click on xServer. You will be prompted for your password.

![setupxs2](https://user-images.githubusercontent.com/59352730/85188518-8fb6cf00-b27d-11ea-9df0-f8f3207f76c8.png)

c. Copy your ‘Key Address’ into a text file.

d. Connect to your xServer dedicated machine and unlock the UI Software interface using the address and certificate you were given, when you are prompted for your password enter it to unlock it.

e. Click on ‘Setup xServer’.

![setupxs3](https://user-images.githubusercontent.com/59352730/85188538-bbd25000-b27d-11ea-90d3-b3037339f155.png)

f. You will be prompted for your ‘Key Address’ from xCore, paste it and click ‘Add Key Address’. The address pasted in this guide is just an example, you will have your unique key address.

![setupxs4](https://user-images.githubusercontent.com/59352730/85188554-e8866780-b27d-11ea-8f41-f354f0ec0617.png)

g. xServer will now return a Server ID (SID), click ‘Copy’ and paste it to a notepad file, you will need this SID to setup xServer on xCore. Click ‘Close’.

![setupxs5](https://user-images.githubusercontent.com/59352730/85188564-ff2cbe80-b27d-11ea-91d9-48cf1692fe01.png)

h. Return to your xCore machine and paste the copied information on the ‘SID’ field. Enter your public xServer static DNS (or IP which is not recommended) on the ‘Network Address’ field and enter your xCore password on the ‘Wallet Password’ field. Select the tier of xServer you want to host by clicking the tiers.

The static xServer DNS is determined by the profile you create on your xCore client, for example:
If your profile name is 'Anna' your address for the setup will be https://xserverpub-anna.xserver.network. 

**The xserverui address is only used by you to host and control your xServer**.

The network protocol should also be set to 'https'.

[LINUX] The default port for the live blockchain is 443. This is the preferred method of hosting xServers.

[WINDOWS] The default port for the live blockchain is 4242.

![setupxs6](https://user-images.githubusercontent.com/59352730/85188591-503cb280-b27e-11ea-8644-6f343052ddd1.png)

i. Click ‘Register’, the funds will be taken out of your xCore balance and moved into a cold wallet that only xServer has access to.

j. The registration process will start, this can take up to ten minutes.

![setupxs7](https://user-images.githubusercontent.com/59352730/85188614-81b57e00-b27e-11ea-80bc-757d90843a47.png)

k. Before and during this period you will see this on your xServer client.

![setupsx8](https://user-images.githubusercontent.com/59352730/85188626-92fe8a80-b27e-11ea-9134-cb460189be2e.png)

l. At the end of the process you will be prompted with this window on xCore. Click 'Close'. At this point you can close your xCore client if you want, only the xServer client needs to stay online and unlocked for your funds to be added to the network and actively stake.

![setupsx9](https://user-images.githubusercontent.com/59352730/85188651-b6c1d080-b27e-11ea-831e-eaa66bdb33a8.png)

m. [OPTIONAL] If your installation failed for any reason, you probably entered some incorrect information on your xServer setup windows on xCore, go over the fields one by one and check what was typed there.

n. On your xServer UI interface you will see this box, wait one minute before unlocking the xServer and click then ‘Start xServer’.

![setupsx10](https://user-images.githubusercontent.com/59352730/85188661-d78a2600-b27e-11ea-98e3-037e7de1e42f.png)

o. Your xServer is now registered and ready to host dApps!

![setupsx11](https://user-images.githubusercontent.com/59352730/85188680-e8d33280-b27e-11ea-9643-06e1d50299a6.png)

You can find our guide for DApp hosting [here](https://github.com/x42protocol/xCore/wiki/Decentralized-Application-Hosting).