This wiki page contains some thoughts and metrics about performance in the scope of *ambi-mesh*. I made some experiments with a NodeMCU that has a WS2812B strip with 120 LEDs connected to it.

### LED strip

When testing the maximum refresh rate of the strip (by triggering white and off in an alternating way), the NodeMCU was able to transmit 254 updates per second (which means 127 white-off cycles). But the change is not visible to the eye; the cycles are only recognizable with slo-motion cameras. When including human perception into the refresh rate, the cycles are clearly visible around 40–70 Hz.

### TCP transmission

The values for the colors that need to be displayed on the LED strip are transmitted via TCP. One pixel is encoded into the hex values for the red, green, and blue parts of the pixel, therefore six bytes (*Note: The payload could, of course, be halved when looking at raw hex values with 4 bits. At the moment, character encoding is used - therefore, 1 byte. Could be optimized in the future.*). The mesh node expects the pixel values to be attached to each other in one data stream; the resulting payload is therefore 120*6 (= 720) bytes (721 bytes with newline character, encoded object size in Python: 754 bytes). When looking at a raw transmission of data (without any mesh capabilities), a transmission of 122 payloads per second was achieved. This transmission blocked the thread of the NodeMCU while the testing TCP client was connected to it. In the scope of *ambi-mesh*, a blocking implementation of the TCP transmission was evaluated (which leads to a raw transmission capability of 118 payloads per second), but it has the flaw that the node cannot receive reconnaissance calls from other clients because it is blocked in the TCP connection loop (and therefore cannot be visible to other clients in the network, although it should be). Therefore, the implementation was adjusted to be non-blocking while preserving the TCP connection. This led to a raw transmission capability of 105 payloads per second.

### TCP transmission + LED strip

The next step was to send payloads to the NodeMCU, which should be parsed (hex values back to one byte for each color red, green, and blue) and then displayed on the LED strip. By using a blocking TCP loop, a refresh rate of 70 frames was achieved; the non-blocking TCP implementation led to a refresh rate of 67 FPS.

### Screen fetch and TCP transmission

I discovered that the main bottleneck of the mesh is the screen fetch operation on the client (making screenshots, which should be processed). In the setup where I made the tests for the previously mentioned data, I was able to make 29 screenshots per second (on my Mac, I was able to get 48 FPS). When taking screenshots, obtaining the data for the desired screen area, and sending the raw data to the NodeMCU (without parsing and displaying the payload), a transmission rate of 22 FPS was achieved.

### Screen fetch + TCP transmission + LED strip

When combining all these parts into the normal operation of the mesh network, I achieved a refresh rate of 20 FPS on one node (Mac: 30 FPS due to more screenshots per second). I also tested the transmission on two nodes, and there I also had 20 FPS. This is thanks to separating the transmission part of the active nodes into different threads. This has a little overhead when replicating onto only one node but is beneficial when transmitting to multiple nodes.