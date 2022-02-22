The configuration node stores the details of the network connection to your Sony audio device.

# Configuration
On the configuration page, you can configure various settings of the node.

## Device Configuration

![Device Settings](img/device_settings.png)

### Name
Optionally enter a name to be displayed - if omitted, the IP address of the device will be shown as label of the node.

### Host
You have to specify the IP address of the device in your local network.

### Port
Enter the IP port number for the API service. Usually this is `10000` for soundbars and receivers (the default value) and `54480` for wireless speakers.

### Discovery
You can also start a device discovery to search for Sony audio devices in the local network. Press the refresh button on the right side of the discovery dropdown box to start or repeat device discovery. After devices have been found, their friendly name, IP address and port number can be taken over into the configuration by selecting an appropriate entry in the dropdown box.

## Recovery Configuration

![Extended Recovery](img/device_recovery_settings.png)

For each service running on the device, a permanent connection is established if there is at least one notify node existing which listens to the service. If the connection gets lost, e.g., in case of a network outage or if the device is fully powered off (i.e., not in standby mode), a recovery mechanism is started. By default, this mechanism tries to reconnect every five seconds for a maximum of five times, before it gives up. This means the device must be reachable again within 25 seconds. In order to cover longer outage times, an extended recovery mechanism can be activated by selecting the option _Extended recovery on connection loss_.

The extended recovery does not replace the default recovery but instead starts after the default recovery finished (gave up). In extended recovery, no errors are emitted anymore in case of failed reconnection attempts. The following attributes can be configured:

### Retries
Specifies the maximum number of retries before extended recovery is stopped. An infinite recovery can be configured by setting the value to `0` (which is also the default, if enabled).

### Retry Delay
Specifies the delay in seconds between a failed reconnection and the next retry.
