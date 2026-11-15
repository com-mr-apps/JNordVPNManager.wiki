|Functionality|||Basis Edition|Supporter Edition|Tool Bar Cmd||
|-|-|-|:-:|:-:|:-:|-|
|nordvpn commands|||||||
||version||x|x||Shows the nordvpnd daemon version|
||--version||x|x||Shows the nordvpn command version|
||account||x|x||Shows account information|
||connect||x|x||_Connects you to VPN_|
|||Quick Connect|x|x|x|Connects you to the nearest VPN Server|
|||Connect to city|x|x||Connects you to a city|
|||Connect to country|x|x||Connects you to country|
|||Connect to region|x|x||Connects you to a region|
|||Reconnect|x|x|x|Does a Reconnect with current settings|
|||Pause Connection Timer|x|x|x|Pauses a connection for a defined time|
|||Reconnect Connection Timer||x|x|Reconnect to the current location (city/country) at a defined time|
||disconnect||x|x|x|Disconnects you from VPN|
||countries||_(1)_|_(1)_||Shows a list of countries where servers are available|
||cities||_(1)_|_(1)_||Shows a list of cities where servers are available|
||groups|||||Shows a list of available server groups|
||login||x|x||Logs you in|
||logout||x|x||Logs you out|
||rate|||||Rates your last connection quality (1-5)|
||register|||||Registers a new user account|
||set|||||_Sets a configuration option_|
|||autoconnect|x|x||Enables or disables auto-connect|
|||tplite|x|x|x|Enables or disables ThreatProtectionLite|
|||defaults|x|x||Restores settings to their default values|
|||dns|x|x||Sets custom DNS servers|
|||firewall|x|x||Enables or disables use of the firewall|
|||fwmark|x|x||Traffic control filter used in policy-based routing|
|||ipv6|x|x||Enables or disables use of the IPv6|
|||routing|x|x||Allows routing traffic through VPN servers and peer devices in Meshnet|
|||analytics|x|x||Help us improve by sending anonymous aggregate data|
|||killswitch|x|x|x|Enables or disables Kill Switch|
|||notify|x|x||Enables or disables notifications|
|||tray|x|x||Enables or disables the NordVPN icon in the system tray|
|||obfuscate|x|x|x|Enables or disables obfuscation|
|||protocol|x|x|x|Sets the protocol|
|||technology|x|x|x|Sets the technology|
|||meshnet|x|x||Enables or disables Meshnet on this device|
|||lan-discovery|x|x||Access printers, TVs, and other devices on your local network|
|||virtual-location|x|x|x|Enables or disables access to virtual locations|
||settings||x|x||Shows current settings|
||status||x|x||Shows connection status|
||[allowlist](https://github.com/com-mr-apps/JNordVPNManager/wiki/Allow-List--%E2%80%90-Whitelist)|||x||Adds or removes an option from the allowlist|
||meshnet|||||Meshnet is a way to safely access other devices...|
||fileshare|||||Transfer files of any size between Meshnet peers securely and privately|
||||||||
|nordvpn Regions||||||_Region Filters_|
||All Regions||x|x|||
||America||x|x||Command `nordvpn connect –group America`|
||Africa/Middle East/India||x|x||Command `nordvpn connect –group Africa_The_Middle_East_And_India`|
||Asia/Pacific||x|x||Command `nordvpn connect –group Asia_Pacific`|
||Europe||x|x||Command `nordvpn connect –group Europe`|
|nordvpn Legacy Groups||||||Legacy Group Filters|
||Standard VPN Servers||x|x||Command `nordvpn connect –group Standard_VPN_Servers [server]`)|
||P2P||x|x||Command `nordvpn connect –group P2P [server]`)|
||Double VPN||x|x||Command `nordvpn connect –group Double_VPN [server]`)|
||Onion Over VPN||x|x||Command `nordvpn connect –group Onion_Over_VPN [server]`)|
||Dedicated IP||x|x||Command `nordvpn connect –group Dedicated_IP [server]`)|
||Obfuscated Servers||x|x||Command `nordvpn connect [server]`) (Setting Obfuscated must be enabled!)|
||||||||
|GUI Server Tree List||||||_Display a list of (filtered) servers_|
||Filter|||||_Define Filter for Servers in Tree List/World Map_|
|||Region|x|x||..by region|
|||Legacy Group|x|x||..by legacy group|
|||Text|x|x||..by a text (min. 3 letters) / Magnifier Icon Tool Tip shows current Filter settings|
|||_internal_||||… additional internal: _Technology/Protocol and virtual server setting_|
||connect||||||
|||by country|x|x||Select the country tree node (`nordvpn connect [arguments country]`)|
|||by city|x|x||Select the city tree node (`nordvpn connect [arguments city]`)|
|||by host||x||Select the host tree node (`nordvpn connect [arguments host]`)|
||Refresh List|||||Download current Server Data from NordVPN Server|
||||||||
|GUI World Map|||||||
||Layer||||||
|||available Servers|x|x||Display available servers (filtered by current filters)|
|||current Server|x|x||Display current server|
|||World Map Background|x|x||Display World Map (outline, color, grey)|
||Map Tool Bar|||||_Commands to switch the mode for map selection with mouse pointer_|
|||Plain Cursor|x|x||switch back to plain cursor (no mouse action on map)|
|||Zoom In|x|x||Click to `Zoom In` the map or select an area with mouse |
|||Zoom Out|x|x||Click to `Zoom Out` the map|
|||Move map|x|x||Click and drag to `Move Map`|
|||Display full map|x|x||Click to `Display Full Map`|
|||Zoom in Current Server|x|x||Click to `Zoom` to current Server|
|||Zoom all Servers|x|x||Click to `Zoom In` all available servers|
|||Select Server|x|x||Click in Map: LMB connect Server / RMB requester  (`nordvpn connect …`)|
||||||||
|GUI Status Line|||||||
||Status Icon||x|x||Icon for current Status: Connected/Disconnected/Warning/Automatic Reconnect (RMB Refresh Status)|
||Status Message||x|x||Current connection status message|
||Collapse/Expand Window||x|x||Button to show/hide Server List Tree and World Map|
||||||||
|GUI Connect Line|||||||
||Commands Tool Bar||x|x||Configurable commands (see column „Tool Bar Commands”)|
||Connection Pause Time Slider||x|x||Pause connection for a defined time|
||Login/Logout Button||x|x||Login/Logout from/to NordVPN|
||||||||
|GUI Menu File|||||||
|| Preferences|||||Application User Preferences|
|||NordVPN Account Expiration Warning|x|x||Warning [n] Days before the NordVPN Accopunt expires  |
|||Auto Connect on Application Start|x|x|x|If disconnected, connects to the last server when the application starts|
|||Auto Disconnect on Application End|x|x|x|Disconnects from VPN when Application is closed|
|||Auto Update Server List|x|x| |Automatic update of the Server List every [n] days|
|||Command Timeout|x|x| |Set the command timeout in seconds|
|||Auto Close Messages|x|x| |Set time in seconds, to Auto Close Messages|
|||Import Settings|x|x||Import User Preferences from a file|
|||Export Settings|x|x||Export User Preferences to a file|
|||Reset all Settings|x|x||Reset User Preferences to Application default values|
||Console on/off||x|x||_Window output Messages/Logging/Tracing information_|
|||Write Log file|x|x||Option to write a log file|
|||Open Console on Program Start|x|x||Option to open the console window on program start|
|||Console Settings|x|x||Options to define the detail of tracing/logging output|
||Exit|||||Exit the program|
||||||||
|GUI Menu NordVPN||||||_Menu to access NordVPN Account/Status information and edit Settings_|
||Edit Settings||x|x||Edit NordVPN settings (`nordvpn set …`)|
|||Save User Defaults|x|x||Save NordVPN User Defaults in Application Settings|
|||Load User Defaults|x|x||Load NordVPN User Defaults from Application Settings|
|||Import|x|x||Import NordVPN Settings from a file|
|||Export|x|x||Export NordVPN Settings to a file|
|||Reset all|x|x||Reset Settings to NordVPN Defaults (nordvpn set defaults)|
||Edit Allowlist|||||_Menu to manage NordVPN allowlist Settings_|
|||Add Port(s)||x||`nordvpn allowlist add ports 12345 12355 protocol TCP`|
|||Remove Port(s)||x||`nordvpn allowlist remove ports 12345 12355 protocol TCP`|
|||Add Subnet||x||`nordvpn allowlist add subnet 127.0.0.1/24`|
|||Remove Subnet||x||`nordvpn allowlist remove subnet 127.0.0.1/24`|
|||Remove All||x||`nordvpn allowlist remove all`|
|||||
|GUI Menu Connect||||||_Menu for NordVPN Server connection_|
||Recent Servers||x|x||Show list of Recent servers for fast connection with specific settings|
||Favorite Servers|||x||Manage list of Favorite servers - connect/add/...|
||VPN Reconnect||x|x|x|Execute command `nordvpn connect [current server arguments]`|
||VPN Quick Connect||x|x|x|Execute command `nordvpn connect`|
||VPN Region Connect||x|x||Execute command `nordvpn connect --group [region]`|
||VPN Disconnect||x|x|x|Execute command `nordvpn disconnect`|
||Login/Logout||x|x||Execute command `nordvpn login` / `nordvpn logout`|
||||||||
|GUI Menu Info||||||_Menu for Application/System information_|
||Welcome||x|x||Show the `Welcome` dialog|
||About JNordVPN Manager||x|x||Show the `About` dialog|
||What’s New||x|x||Show the `What’s New` dialog|
||System Info||x|x||Show the `System Info` dialog|
||||||||
|GUI Menu Diagnostics||||||_Menu for Diagnostics_|
||Download Speed Test|||x||Start download connection Speed Test|
||Check Log Files||x|x||Display NordVPN Deamon log files|

_(1) via Country/City Server Tree_