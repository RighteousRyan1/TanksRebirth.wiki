# A Simple Understanding

What Online Multiplayer entails:

- UDP Protocol
- P2P Connection
- **No Port Forwarding**

## Steps

In order to play multiplayer in this game with your friends, you need to set-up a [Hamachi](https://www.vpn.net) account and server.

Once you've installed LogMeIn Hamachi, you will need to make an account.

![image](https://images-ext-1.discordapp.net/external/o49dxSkIlhxatNpYdGBczKqpTpo_H6YBJQdJACj8fS8/https/user-images.githubusercontent.com/60587654/203600453-202ab799-9203-4d3d-9970-b1ca2a3a1db3.png?width=300&height=183)

Once you've created your account and signed back in, you are, if you are hosting, going to need to "**Create a new network**."

Once you're there, enter the Network ID (the username of the network) and the password of the network (and then confirm it).

![image](https://user-images.githubusercontent.com/60587654/203601592-67f7db24-ee8a-4fc0-b37e-46f620b083c6.png)

Once that's done, you will now be sitting in a Hamachi VPN server, which essentially links your computer to others. Do note that the IP given to each person is ***not that person's real IP address, it is just a temporary IP***.

Have all other people "**Join an existing network**" from the main Hamachi menu. All they have to do is simply put in the Network ID and its respective password, and they should be connected.

## How to Connect to Each Other

Hamachi is generally blocked by your computer's firewall. If pinging them (shown below) does *not* work, you will have to do something about it.

![image](https://user-images.githubusercontent.com/60587654/203604437-ff64b3a3-e250-4c86-b093-5fd6b26216cd.png)

Some things you can do are:
1) Disable your Firewall temporarily
2) Whitelist Hamachi on your firewall via these steps:
    - In Windows, go to **Control Panel** > **System and Security** > **Windows Firewall**.
    - In Windows Firewall, on the left side of the window, click **Advanced Settings**. The Windows Firewall with Advanced Security window is displayed.
    - At the top of the Advanced Settings window, go to **Action** > **Properties**.
    - On the **Domain Profile** tab under State, look for **Protected network connections** and click **Customize**. The Protected Network Connections for the Domain Profile window is displayed.
    - Under **Network Connections**, *clear* the checkbox for Hamachi. Leave all other options selected.
    - Click OK to save your changes.
    - Repeat steps 4-6 on both the **Private Profile** tab and **Public Profile** tab.
    - Now you should be able to ping clients using Hamachi.
        - Do note that it may be named something other than `Hamachi`. Use the `ipconfig` command in `cmd` and see if the `IPv4 Address` of a connection adapter matches the Hamachi connection you may be in. For example:

![image](https://user-images.githubusercontent.com/60587654/220226471-17ed923b-79b7-429c-8b74-a93c2857123a.png)
![image](https://user-images.githubusercontent.com/60587654/220226575-98348ff5-5354-49d3-8ca7-7c78815c913d.png)


Once that is done, you will want to open Tanks Rebirth.

Navigate your way to the "Multiplayer" menu.

You will have a list of credentials that will need to be entered in.

### Steps

If you are the ***HOST***, you will need to input your private IP or just `localhost` into the "**Server IP Address**" text box.
You can make the port practically anything, but I personally recommend `7777`.

Be sure to give yourself a username and give the server a name, and give the server a password, but only if you plan on hosting a port forwarded server yourself. Otherwise, the password isn't particularly important.

After that, simply press "**Create Server**"

![image](https://user-images.githubusercontent.com/60587654/203605600-c84ae143-d286-49ea-9bb3-e089ba4cf60d.png)

You will know if you did something right if you see this on the right of your screen, or something similar (as the graphic/display may be changed in the future)

![image](https://user-images.githubusercontent.com/60587654/203607851-4b254e04-dcb0-4ac4-b211-f190d157c185.png)

If your friend(s) is/are connected to your Hamachi network, all they have to do is right click your (the host's) name in Hamachi, then press "**Copy Address**." Then, all they need to do is put said IP into the "**Server IP Address**," and also being sure they are using the Port you started the server with (i.e: `7777`)

After that, if they press "**Connect to Server**," they should appear in your server. However if it doesn't work, it's because Hamachi may be finnicky. Keep trying if it doesn't work.

As a way to check your connection eligibility, you can **ping** your peers by double clicking them or right clicking and pressing **Ping** within Hamachi's user interface.

When they are connected, it will display their username under yours, with their client ID in parentheses `()` next to it.

![image](https://user-images.githubusercontent.com/60587654/203608590-f15f35d8-19cc-43b1-b3fd-67e24d34c500.png)

For the time being, ***BE ABSOLUTELY SURE THAT BOTH PLAYERS OWN THE CAMPAIGN OF THE HOST'S CHOOSING***. Otherwise, other clients will reject or even crash.

Happy tanking!
