Welcome to the Xiot Framework wiki!

The purpose of this wiki is to help anyone interested to use and/or collaborate to this project.

Let's first look at how it's working right now, from a user perspective.

To have something usefull, you will need to have at least two esp8266 based boards. I obviously haven't tested them all, but a few should be compatible, and I'll list the one I've actually successfully used.

One one, you will flash the code in the iotinator directory, and it will be the "master".

On the other one you will flash one of the available modules: iotSwitch, iotXenia, iotLeak...

For now (2018/05/25) only iotSwitch can actually be useful the others are work in progress and "forget me not" landmarks.

So let's say you flashed iotSwitch.

What happens next?

Here is an illustrated chronology:

| Action you take | iotinator screen | Module screen |
|-|-|-|
| Power iotinator up.  | <img src="/reivaxy/iotinator/blob/master/resources/itoniator_init.jpg" width="200px"/>| |
||The screen is showing the module's name "iotinator", then a steady wifi icon "outbound", then the default ssid "iotinator" opened by the module as an Access Point, and the "Please initialize" message.||




