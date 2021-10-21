# Shelly powered internet-connection monitor

The idea behind this project is to monitor a router's internet connection and restart the router if the connection fails for a defined period of time. 

Some routers can't properly reconnect to the internet without a restart. If the router is on a remote place (e.g. a holiday house) it's not possible to restart the router manually. Let's take the a new Shelly Gen2 Device with its powerful scripting engine.

## What's needed?
* A Shelly Gen2 device such as the new **Shelly Plus 1**.
* At least Firmware 0.9 Beta1
* A router with Wifi and allmost permanent Internet connection
* Router connected to the Shelly's Output.
* a Website with just a few bytes of content which we can monitor.

## Setup
First of all we need to wire the Shelly behind the outlet where the router is connected to. Then join the Shelly to the routers Wifi. Once you're connected to the Wifi go to the local HTTP interface of the Shelly, e.g. `http://<shelly-ip>`

We need to setup an auto-on timer first. That ensures the router is always powered on and if we shutdown the relay with our script it automatically turns on again.

### Auto-on timer
In my setup I use a 2 seconds timer:

![Auto-On timer](images/auto_on_timer.png)

### Add the script

Next click on the <script> button, then click "add Script"

![Add Script](images/add_script.png)