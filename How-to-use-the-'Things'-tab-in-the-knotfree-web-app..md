### The 'Things' tab:

#### This page of the web app is simply a list of buttons that can be used to send command to an IOT device and display the result. 

This wiki page is [live on github](https://github.com/awootton/knotfreeiot/wiki/How-to-use-the-%27Things%27-tab-in-the-knotfree-web-app.)
There are also instruction for setting up a thing in the [substack for building an IOT thermometer](https://wootton.substack.com/p/assembling-the-temperature-thing). You should seriously consider subscribing to that. 

### It looks like this:

<img width="512" alt="ThingsPageEmpty" src="https://github.com/user-attachments/assets/dcdf6f73-1a5c-4655-9dd8-d30baf03ffb8">

#### How to set up a thing.

You will need 2 things. These were obtained when you built or set up your device:

* The name of the thing. As an example you can use: **a-thermometer-demo_iot**
* The admin password for that thing. As an example you can use: **myFamousOldeSaying**

Simply click on the 'Step 1: Enter long name' box and paste in the name.

Then click on the 'Step 2: Admin password' box and paste in the password.

### It will now look like this: 
<img width="512" alt="PickACommandState" src="https://github.com/user-attachments/assets/2cda2ab0-72b3-47c5-a496-e6206d27eb9b">

Click on the 'Pick a command' button and a huge [list of commands](https://github.com/awootton/knotfreeiot/wiki/Mqtt5nano-device-commands.) will pop up for you to choose from. 
The only one interesting right how is '[get f] temperature in F🔓' so pick that. Note that the unlock icon (🔓) means that this command can be accessed without using a password. Yes, I know that looks like a lock but it's actually an **unlocked** lock.

### Once that is done it looks like this: 
<img width="512" alt="Thing-get-f" src="https://github.com/user-attachments/assets/0f8b489c-014f-4ce7-a339-90a663030820">

Just press the 'get f' button to get the temperature.

Note: there is a menu icon (☰) in the upper right with options to pick a different command, duplicate this item and more.

### Fun fact. The non-encrypted commands (🔓) can we accessed from any browser 
Like this: [http://a-thermometer-demo_iot.knotfree.io/get/f](http://a-thermometer-demo_iot.knotfree.io/get/f) where /get/f is the command. 

A list of all the commands is here [http://a-thermometer-demo_iot.knotfree.io/help](http://a-thermometer-demo_iot.knotfree.io/help)

This thermometer is in my backyard in Reno.

### Even more Fun Fact.

One can use the 'Names' tab in the knotfree [webapp](https://knotfree.net) to 'own' a name (a Domain Name).
Then,
if one is using knotfree (149.28.250.163) as a dns provider (instructions elsewhere), or if the powers that be approve the .iot names for public use then one can access this thermometer directly by name. eg [http://a-thermometer-demo.iot/get/f](http://a-thermometer-demo.iot/get/f). 

Please sign [the petition](https://chng.it/YMmpHyjYwQ) to make iot names available.


