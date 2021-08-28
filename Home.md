# Welcome to the 3CX-PowerShell wiki!

**The use of the scripts are at your own risk, care should be taken when running scripts against live systems**

## Extensions

The [Extensions.ps1](https://github.com/AaronFalzon/3CX-PowerShell/blob/main/Extensions.ps1) script is to obtain all the information that would be displayed on the web interface when you click to edit an extension.

it is currently designed to get the list of extensions then loop through them displaying some of the extension information, you can expand this by displaying other information within $ext.content, this data is Json and can be easily converted using convert-From-Json.

## System Status

The [SystemStatus.ps1](https://github.com/AaronFalzon/3CX-PowerShell/blob/main/SystemStatus.ps1) script will present the user with all the information on the dashboard of 3CX.

