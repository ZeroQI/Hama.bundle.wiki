#Installing [Hama](https://github.com/ZeroQI/Hama.bundle) and [ASS](https://github.com/ZeroQI/Absolute-Series-Scanner) on Ubuntu.
This works for me on Ubuntu 16.04 and requires unzip (apt-get install unzip) to be installed by the user

##installing:
```bash
service plexmediaserver stop
mkdir -p '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Scanners/Series'
wget -O '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins/master.zip' https://github.com/ZeroQI/Hama.bundle/archive/master.zip
wget -O '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in.Support.folders.zip' https://github.com/ZeroQI/Hama.bundle/releases/download/v1.0/Plug-in.Support.folders.zip
wget -O '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Scanners/Series/Absolute Series Scanner.py' https://raw.githubusercontent.com/ZeroQI/Absolute-Series-Scanner/master/Scanners/Series/Absolute%20Series%20Scanner.py
unzip '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins/master.zip' -d '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins/'
unzip '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in.Support.folders.zip' -d '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/'
mv '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins/Hama.bundle-master' '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins/Hama.bundle'
rm '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in.Support.folders.zip'
rm '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins/master.zip'
chown -R plex:plex '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Scanners'
chmod 775 -R '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Scanners'
chown -R plex:plex '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins'
chmod 775 -R '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins'
chown -R plex:plex '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support'
chmod 775 -R '/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support'
service plexmediaserver restart
```

##Updating (Should work now)
This isn't working correctly with the file permissions being changed.
```bash
sudo service plexmediaserver stop
cd /var/lib/plexmediaserver/Library/Application\ Support/Plex\ Media\ Server/Plug-ins/Hama.bundle
sudo git reset --hard && sudo git pull
cd /var/lib/plexmediaserver/Library/Application\ Support/Plex\ Media\ Server/Scanners/Series/
wget -N  https://raw.githubusercontent.com/ZeroQI/Absolute-Series-Scanner/master/Scanners/Series/Absolute%20Series%20Scanner.py && cd
sudo chown -R plex:plex /var/lib/plexmediaserver
sudo chmod 775 -R /var/lib/plexmediaserver
sudo touch /var/lib/plexmediaserver/Library/Application\ Support/Plex\ Media\ Server/Plug-in\ Support/Data/com.plexapp.agents.hama/StoredValues
sudo chmod 777 /var/lib/plexmediaserver/Library/Application\ Support/Plex\ Media\ Server/Plug-in\ Support/Data/com.plexapp.agents.hama/StoredValues
sudo chown plex:plex /var/lib/plexmediaserver/Library/Application\ Support/Plex\ Media\ Server/Plug-in\ Support/Data/com.plexapp.agents.hama/StoredValues
sudo service plexmediaserver restart
```