# ESP

When the setup is completed, you can supply your ESP with power and wait for it to start.

## Initial configuration

When the mesh application is started for the first time, the ESP does not have any saved configuration in its EEPROM and therefore opens an access point called **Ambient Light Station** to which you can connect with any WLAN enabled device (password is config1234). After connecting, you can access the website of the ESP by typing the IP of the ESP into any browser. In the provided HTML form, you can enter values for your local network SSID and its password, so that the ESP can connect to your network. Also, you have to provide the number of LEDs that your connected stripe has. After submitting the form, the ESP will reboot and load the saved configuration from the EEPROM. In this process, it will also generate a UUID for its operations on the network. After rebooting, it will try to connect to your network. When it fails, the configuration will be reset, and you can try again.

## Mesh mode

When the ESP successfully connects to your network, the node will start mesh mode and provide the following functionality:

* Provide a website at port 80 of its IP that displays the UUID of the device and makes it possible to reset the device.
* Provide a UDP multicast server that listens to the multicast address 239.100.101.102 with port 6000 for incoming reconnaissance messages from clients.
* Provide a TCP server that listens to port 6001 of its IP and accepts direct connections from clients that gained the mesh node IP via the UDP multicast server.

The execution of the distinct handlers is non-blocking, which has an impact on performance while receiving data streams via TCP when a client is sending stripe values to the ESP. But in that way, the client can still respond to other requesting clients in the multicast scope that it is busy with another client.

# Python client

When the local setup is completed, you can run the Python script to start the client application. The client will now send a multicast message to the above-described designated IP and wait for mesh nodes to respond. Afterwards, it will display a tkinter window with the available nodes. When there is no node available, a message box with a warning will be displayed.

<img width="712" alt="image" src="https://github.com/4KevR/ambi-mesh/assets/50447092/1021726c-48bd-4f1f-b571-99c53dbecd0e">

Here, you can refresh the view, resend a multicast message, or select one (or more) mesh nodes from the list that you want to connect to. After selecting all the desired mesh nodes, a new window will open where you can select the screen area of your device that will be replicated onto the LED stripe (the title of the window is the UUID of the mesh node). The line you draw will be interpolated for all the LED pixels that a specific stripe has.

<img width="712" alt="image" src="https://github.com/4KevR/ambi-mesh/assets/50447092/37a87c4b-5930-4633-9c7c-cafed48a70b5">

In the meantime, the selected mesh node will set its LED stripe to white so that you know which stripe you are setting at the moment. At the beginning, the canvas is empty, and you can start your selection by clicking on the circles. The green circle marks the beginning of the LED stripe, and the red circle marks the end. The UI makes sure that you only draw interconnected lines. You can remove the last element of this "queue" by clicking the red circle again. When you are happy with your selection, you can click submit. For the selection, a time of two minutes is allocated; after that, the mesh node will reset the connection to be able to receive connections from other clients in case your client breaks.

In case you selected more than one node, subsequent selecting windows are displayed until all the mesh nodes have a screen area configured. After the configuration, the client starts sending its screen pixel values for the interpolated points of your screen area selection for the specific mesh node.

A new window will open, which displays a button that will gracefully close the connections and terminate the client application. When the shutdown is not graceful, the mesh nodes will reset themselves after a timeout of 15 seconds.

<img width="260" alt="image" src="https://github.com/4KevR/ambi-mesh/assets/50447092/35eb6f28-d34a-4b4e-af46-0410b00313cb">

