Install OpenVPN Network Manager for Gnome:<br>
`sudo apt-get install network-manager-openvpn-gnome`

Save your OpenVPN config and certificate(s) to a permanent location.<br>
Then configure or import your OpenVPN config via Gnome Settings > Network > VPN<br>
Remember to edit and set <i>Use this connection on for resources on its network</i>.<br>

For ScreenConnect Host access, download and execute the script when joining a machine:<br>
`chmod 777 ScreenConnect.ClientSetup.sh`<br>
`./ScreenConnect.ClientSetup.sh`

If not already available, install the Java Runtime Environment:<br>
`apt install default-jre`

You should be able to access and join a ScreenConnect Host session now!