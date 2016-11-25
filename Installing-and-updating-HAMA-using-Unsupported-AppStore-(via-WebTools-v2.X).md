The Unsupported AppStore for Plex is part of [WebTools v2.X](https://forums.plex.tv/discussion/126254/rel-webtools-2-x/p1)

### INSTALL
- Install [WebTools from GitHub](https://github.com/dagalufh/WebTools.bundle) by [downloading](https://github.com/dagalufh/WebTools.bundle/releases/tag/2.3) and extracting it in to the proper directory (the **Plug-ins** folder for your particular system), using "git clone" command in linux, or use the [EasyInstaller](https://github.com/ukdtom/WTInstaller/releases/tag/1.2) for Asustor, QNAP, Synology, and Windows
- You may need to restart Plex after installing it for the WebTools page to start working, needed for the following steps
- Once installed, go to your WebTools local webserver location in a browser (usually http://\<plex_server_name_or_IP\>:33400/), log in to it, and then from the top menu click on the **Choose Module** dropdown and select the **Unsupported AppStore**
- Near the top of the Unsupported AppStore page, there is the **To automatically download and install a channel for Plex, enter it's GitHub link below entry:** box
- Paste the url "https://github.com/ZeroQI/Hama.bundle" in there and click the **Install** button
- After it is done, create the agent data folders by downloading [Plug-in.Support.zip](https://github.com/ZeroQI/Hama.bundle/releases/download/v1.0/Plug-in.Support.zip) and extracting it so the included **Plug-in Support** folder is added to your similarly named Plex folder 

### UPDATE
- Log in to **WebTools** and **Unsupported AppStore** page as above
- HAMA is not known to the Unsupported AppStore so it shows up as "Unknown", so click the **Unknown (X/X)** button to show info about unknown installed apps, and then find the "Hama" entry/section
- You'll be able to see the latest date you installed/upgraded HAMA next to **Installed:**
- Click the **Check for Updates** button to have it populate the **Latest Update on Github:** field by checking GitHub
- If the **Lastest Update on GitHub** date is newer that the **Installed** date, click the **Re-install with the lastest update** button to have it upgrade for you
