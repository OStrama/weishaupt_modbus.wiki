**The WebInterface is EXPERIMENTAL and unstable. When completely failing it can effect the heatpump controller.**
**Use careful and and not unattended.**

You have to enable it at the heatpump in OEM mode.
Go to Fachmann. When prompted for an code enter 21. Be carefull, this allowes you to change values you are not supposed to do.
In the options there you can enable json.

You have to enable the Webinterface: 

<img width="564" height="1143" alt="image" src="https://github.com/user-attachments/assets/95336a06-975f-4266-8044-e6e0e54f1ecd" />

Then the next configuration step shows:

<img width="564" height="1143" alt="image" src="https://github.com/user-attachments/assets/ec545304-095e-46bb-9862-8ea0c24fddc6" />

You have to go the the webinterface of your heatpump and create a username & account. 
When you have logged in go to "Profi Modus" => "Info" and copy the url.
It should look like this one: 10.10.1.225/settings_export.html?stack=0C00000100000000008000**F9AF**010002000301
The Token is bold in the example above. In future version i will try to automatically detect the token.

Insert the Username, Password and token into the configuration. 

In the last step you should tick the boxes what you want to poll. It is probably a good idea to only poll data you need. Most of the values are present in the modbus part. 