There is no official way to test your BAR map in multiplayer.

This is not an official way to test your BAR map in multiplayer either.

If you break something, like your entire computer, I cannot help you.

| 🚨Warning🚨 DO NOT run this on the open internet. I cannot emphasize enough how bad of an idea it would be to treat this as an actual server. If you believe you know what you are doing to run it online, you are likely experiencing the Dunning-Kruger effect, because a competent person would know better. |
| :---- |

With those disclaimers out of the way, if you are still certain you wish to continue, read on.

# “I heard I can play my custom maps online?”

Mockyon is a simple pseudo-server for Tachyon clients to connect to for development testing. As a result of its available feature set, it happens to be functionally possible to host matches, including those using unofficial maps. Since it is a Tachyon server, you have to use a Tachyon-compatible client to connect to it. Read below on how to do this.

# Step 0: Prerequisites

Files are not precompiled into executables. I recommend Git be used to acquire the source code linked below. If you are not into command lines, GitHub has desktop software that will provide a GUI for you.

Node.JS will need to be installed to build and run the source code. You will need version **22.18.0** for `bar-lobby` to build properly. Mockyon can use this version as well.

You will need some kind of Virtual LAN like Radmin VPN, if you intend for remote players (presumably that you trust) to join you on the server.

# Step 1: Install Client or Build Modified client

The current release version of `bar-lobby` will connect just fine to Mockyon, but will not be able to directly select or view local-only maps. As long as you install the map and set the right name on the server (see further below) it will load when the match begins. If you do not need to access the map in the client, simply install a recent release:

* Releases: [https://github.com/beyond-all-reason/bar-lobby/releases](https://github.com/beyond-all-reason/bar-lobby/releases)  
* Live Development Build: [https://github.com/beyond-all-reason/bar-lobby/actions/workflows/build.yml?query=branch%3Amaster](https://github.com/beyond-all-reason/bar-lobby/actions/workflows/build.yml?query=branch%3Amaster) (Click on the most recent build and select the appropriate “Artifact” for your OS)

If you do want to directly select and view local-only maps, including to launch them in single-player skirmishes, you need to get the source from this branch [https://github.com/Hectate/bar-lobby/tree/offline-only-maps](https://github.com/Hectate/bar-lobby/tree/offline-only-maps) and build it for yourself. Once the code is in its own folder, run each of these in order from the command line in that folder:

* `npm install` to install dependencies  
* `npm buildall:win` or `npm buildall:linux` to generate the executables for your OS

The build output will be an installer or AppImage in `/dist` that can be run to install/use this modified version.

You can also run it directly with `npm run start` instead of building, however this is meant to be a live-development version and loading will be slower as a result.

# Step 2: Build and Run Mockyon

First, get the source from [https://github.com/Hectate/mockyon](https://github.com/Hectate/mockyon) into its own folder. As with the client, you will need to `npm install` to set up all dependencies.

Upon first use (or anytime the source code has been modified) you will want to either use:

* `npm run build` (rebuilds the server but does not launch it)  
* `npm start` (rebuilds and then launches the server)

In either case, once the server has been built at least once, you can use `npm run serve` to immediately launch it without doing a re-build.

When running, the will output logs to the terminal, including the password set and IP address(es) the server is live on. Typically you can connect via your web browser directly at [http://localhost:8080/admin/](http://localhost:8080/admin/) to view the admin panel.

# Step 3: Connect to the server

When you launch `bar-lobby`, you can connect to the Mockyon server with the following steps:

* Once everything is installed, select Play Offline  
* Enable Dev Mode in the settings (Gear icon at top right).  
* Once that is done, the bottom right corner will have a small tools icon.  
* Click it, and then click Lobby Server Settings.  
* In the text field, enter your Mockyon server address (e.g. `ws://localhost:8080/tachyon` ) and press Enter (or click Add).  
* Your entry will now be in the dropdown, select it there to set it as the active server.  
* When offline, the (Close) X in the top right will pop-up an option to Login (or Quit to Desktop).  
* If you entered the address correctly, when you try to log in, you will be routed to the Mockyon server’s login page.  
* Enter the name you want to go by while connected, and the server password.  
* Once done, the browser window/tab can be closed and the client will still be connected to the Mockyon server.

Clients on other computers will need to use the server’s actual IP address, for example `ws://192.168.1.10:8080/tachyon`, to connect instead. 

# Step 4: Install the map

With the Dev Tools sidebar open, click the “Open Assets Dir” button. Your file explorer should open to the path where your assets are installed, and you should have a `maps` directory present. Open that directory and then copy your custom map SD7 file into that directory.

# Step 5: Configure a lobby

From the Admin screen in the browser, which will probably be at [http://localhost:8080/admin/](http://localhost:8080/admin/) unless you changed some settings or are connecting remotely, you will need to do the following steps:

1. Download a desired engine version (e.g. `2026.07.04`).
   1. The Dev Tools Sidebar in the client can show you which versions are installed, which should generally always be the latest version of both the game and the engine.

2. Click the Start AutoHost button and wait for it to load

3. Use the Create Lobby button to configure a new lobby
   1. Use a game version that is compatible with your engine version. If uncertain, just check what works together to launch a single player game in the client.

4. Make sure that your custom map and game version names are correct\!

   1. For the map name, you can check the name by looking it up in the client under Library \> Maps (if you are using the modified client)

5. Clients that join the lobby are automatically put in the spectators group. The Admin panel can assign them to specific teams. Changing the AllyTeam/Team settings will make everyone spectators again.

Because this is not intended to be a real server, there is no persistence. Shutting down the server will lose any settings that you have established that are not part of the code or an env var.

# Step 6: Launch the match

When all connected clients are prepared to launch, start the battle in the client. If all was configured correctly, members of the lobby should shortly find themselves connecting to the match and playing on the custom map\!
