Node for controlling a Sony audio device via the Audio Control API. Upon receiving an input message, this node sends requests to a Sony audio device and provides the returned responses in a configurable form. The details of the request can be set via the node's configuration page or retrieved from input messages or context variables.

The control nodes can also be chained in order to perform certain actions one after another. This is independent from the action actually returning result data or not. Depending on the configured output property rules (see chapter [Output Configuration](#output-configuration) below for more information), the option _Pass incoming messages on to the output_ might need to be enabled and the option _Send message only if msg.payload has been set_ might need to be disabled for this to work.

# Configuration
On the configuration page, you can configure various settings of the node.

## General Configuration

![General Settings](img/general_settings.png)

### Name
Optionally enter a name to be displayed - if omitted, depending on the selected action either the selected command or the specified API will be shown as label of the node.

### Device
You have to select the Sony audio device to connect to from the dropdown box (or create a new device configuration if not yet done).

## Request Configuration
![Request Settings](img/control_request_settings.png)

### Action
Here you can select the action to be performed when an input message arrives at the node's input port. The first two categories can be used to send a predefined built-in command to the device and the third category is used to directly specify the API to be called on the device.

| Category | Description |
|----------|-------------|
| [control device](#control-commands) | Sends a control commands to the device. |
| [retrieve data](#information-retrieval-commands) | Sends an information retrieval command to the device. |
| [call API](#api-call) | Calls a specific API on the device. |

### Control Commands
The node has the following predefined control commands built-in. Depending on the selected command, further widgets may appear to configure the details of the command.

#### Power ON
Switches on power of the device.

#### Power OFF
Switches off power of the device (depending on the device and its configuration, this means either turning off power completely or going into standby mode).

#### Standby
Transitions the device into standby mode (not supported by all devices).

#### Reconnect
Tries to reconnect to the device after a connection loss. This applies to the permanent connection to the device for receiving notifications and only has an effect if there is at least one notify node running which lost the connection to the device.

#### Set Volume
Sets the current volume for a specific zone of the device. If _Relative volume_ is activated, the value is a relative volume step, otherwise it is an absolute volume level. If _All zones_ is activated, the command affects all zones (or the only output if the device does not support zones).

![Set Volume](img/control_set_volume.png)

#### Mute
Mutes the audio output on a specific zone of the device. If _All zones_ is activated, the command affects all zones (or the only output if the device does not support zones).

#### Unmute
Unmutes the audio output on a specific zone of the device. If _All zones_ is activated, the command affects all zones (or the only output if the device does not support zones).

#### Toggle Mute
Toggles between muted and unmuted audio output on a specific zone of the device. If _All zones_ is activated, the command affects all zones (or the only output if the device does not support zones).

#### Set Source
Sets the currently active audio source for a specific zone of the device. In case of an HDMI, a video-in or a line-in source, the port can be specified and in case of an FM radio source, the preset number can be specified. If _All zones_ is activated, the command affects all zones (or the only output if the device does not support zones).

![Set Source](img/control_set_source.png)

#### Set Sound Settings
Sets (if required multiple) sound settings on the device. In the settings list you can add new rows each representing a sound setting. You can choose the setting from the dropdown box and then select the setting's value from a second dropdown box.

![Set Sound Settings](img/control_set_soundsettings.png)

#### Set Speaker Settings
Sets (if required multiple) speaker settings on the device. In the settings list you can add new rows each representing a speaker setting. You can choose the setting from the dropdown box and then depending on the selected setting, either select the setting's value from a second dropdown box or change its value in the numeric input box.

![Set Speaker Settings](img/control_set_speakersettings.png)

#### Set Playback Settings
Sets (if required multiple) playback mode settings on the device. In the settings list you can add new rows each representing a playback mode setting. You can choose the mode type from the dropdown box and then select the mode's value from a second dropdown box.

![Set Playback Settings](img/control_set_playbacksettings.png)

#### Stop
Stops the current audio playback on a specific zone of the device. If _All zones_ is activated, the command affects all zones (or the only output if the device does not support zones).

#### Toggle Pause
Toggles between paused and playing state on a specific zone of the device. If _All zones_ is activated, the command affects all zones (or the only output if the device does not support zones).

#### Skip Previous
Skips to the previous or the beginning of currently playing content on a specific zone of the device. If _All zones_ is activated, the command affects all zones (or the only output if the device does not support zones).

#### Skip Next
Skips to the next content on a specific zone of the device. If _All zones_ is activated, the command affects all zones (or the only output if the device does not support zones).

#### Scan Backward
Scans forward in the currently playing content on a specific zone of the device. If _All zones_ is activated, the command affects all zones (or the only output if the device does not support zones).

#### Scan Forward
Scans backward in the currently playing content on a specific zone of the device. If _All zones_ is activated, the command affects all zones (or the only output if the device does not support zones).

### Information Retrieval Commands
The node has the following predefined information retrieval commands built-in. Depending on the selected command, further widgets may appear to configure the details of the command.

#### Get Power Status
Retrieves the current power status of the device.

#### Get SW-Update Information
Retrieves information if a firmware update is available for the device. If _Check online for software updates_ is activated, the device will check for latest software updates over the Internet.

![Software Update Options](img/control_swupdate_options.png)

#### Get Volume Information
Retrieves information about current volume and mute status on a specific zone of the device. If _All zones_ is activated, the command retrieves information for all zones (or the only output if the device does not support zones).

#### Get Source
Retrieves the currently active audio source on a specific zone of the device. If _All zones_ is activated, the command retrieves information for all zones (or the only output if the device does not support zones).

#### Get Sound Settings
Retrieves a specific or all current sound settings on the device.

![Set Sound Settings](img/control_get_soundsettings.png)

#### Get Speaker Settings
Retrieves a specific or all current speaker settings on the device.

![Set Speaker Settings](img/control_get_speakersettings.png)

#### Get Playback Settings
Retrieves a specific or all current playback mode settings on the device.

![Set Playback Settings](img/control_get_playbacksettings.png)

### API Call
Instead of using one of the predefined built-in commands, you can also directly call an API on the device. This gives maximum flexibility but requires some knowledge of the Sony Audio Control API, see the [reference documentation](https://developer.sony.com/develop/audio-control-api/documentation/api-reference) for more details about the different APIs and their parameters. **Note:** Unfortunately Sony has documented only a subset of the actually existing APIs, but you can use the [getSupportedApiInfo](https://developer.sony.com/develop/audio-control-api/documentation/api-reference#_getsupportedapiinfo_v1_0) API to get a list of all APIs supported by the device.

#### API
In this field, you have to enter the API to call in the form `service`.`method`@`version`.

![API](img/control_api.png)

There are different possibilities how to specify the API:

| Selection | Description |
|-----------|-------------|
| string | API specified as string, additionally supporting templates. The syntax is based on the Nunjucks templating engine and thereby very powerful. All properties from the input message are available as template variables, for more information please refer to the [Nunjucks documentation](http://mozilla.github.io/nunjucks/templating.html). |
| env variable | An environment variable or a string including environment variables. |
| global. | A global context variable to take the API from. |
| flow. | A flow context variable to take the API from. |
| msg. | A message property to take the API from. |

##### Examples
API specified as static string:
```
system.setPowerStatus@1.1
```

API specified as string with templates taking service, method and version from `msg.service`, `msg.method` and `msg.version` of the input message:
```
{{service}}.{{method}}@{{version}}
```

#### Parameters
Here you must specify the parameters that should be sent along with the API to the device.

![API Parameters](img/control_api_parameters.png)

Parameters must be specified as object or as string containing JSON that is parsable to an object. **Note:** The extra array around the parameters as described in the Sony Audio Control API reference is not required. If the API to be called does not require parameters (i.e., `[]` according to reference documentation), `null` should be passed here.

Also here you have various possibilities how to specify the parameters:

| Selection | Description |
|-----------|-------------|
| JSON | Parameters specified as static JSON object. |
| expression | A JSONata expression to create a dynamic set of parameters built on top of the properties from the input message, context variables or environment variables. All message properties are available as expression attributes, for more information please refer to the [Node-RED documentation](https://nodered.org/docs/user-guide/messages) as well as the [JSONata documentation](https://docs.jsonata.org/overview.html). |
| env variable | An environment variable or a string including environment variables. |
| global. | A global context variable to take the parameters from. |
| flow. | A flow context variable to take the parameters from. |
| msg. | A message property to take the parameters from. |

##### Examples
Parameters for `audio.setAudioVolume@1.1` specified as static JSON object:
```javascript
{"output": "extOutput:zone?zone=2", "volume": "12"}
```

Parameters for `audio.setAudioVolume@1.1` specified as JSONata expression where the zone is taken from `msg.zone` of the input message and the volume is taken from flow variable `audioVolume`:
```javascript
{"output": "extOutput:zone?zone=" & zone, "volume": "" & $flowContext("audioVolume")}
```

## Output Configuration
Here you can define rules that set output message properties or context variables when receiving a response from the device. Each entry in the list stands for a rule setting either a message property, a global variable or a flow variable. If the input message is passed on to the output (see further down for more information about this option), the rules for message properties overwrite content of existing properties from the input message.

![Output](img/output_properties.png)

For each rule, you can select the type of content to be applied:

| Selection | Description |
|-----------|-------------|
| [filtered data](#filtered-data) | Filters the raw data coming from the device using different criteria. |
| [unfiltered data](#unfiltered-data) | Either the complete block of unprocessed data as it comes from the device or a specific part from it. |
| env variable | An environment variable or a text including environment variables. |
| string | Static text or text containing [templates](#templating). |
| number | An arbitrary static number. |
| boolean | A static boolean value (true or false). |
| JSON | Static content specified in JSON format. |
| expression | A [JSONata expression](#jsonata-expressions) to create dynamic content built on top of the original data coming from the device. |
| buffer | A static binary buffer. |
| timestamp | The time when the response arrives. |

### Filtered Data
Filters extract essential data out of the raw response coming from the device. Each filter corresponds to a specific API on the device and if the API of the response does not match a configured filter, it does nothing.

#### Auto
This is a special filter which does not filter data on its own but instead automatically selects a filter matching the API of the response.

#### Powered
Results in `true` or `false` depending on wether the device is powered on or not. The auto filter will always select this filter for the _getPowerStatus_ API.

#### Standby
Results in `true` or `false` depending on wether the device is in standby mode or not.

#### Software Update
Results in `true` or `false` depending on wether a software update is available for the device or not.

#### Absolute Volume
Extracts the absolute volume level from the response. The auto filter will always select this filter for the _getVolumeInformation_ API. Depending on wether a specific or all zones have been requested by the command, the result is either a single attribute or an array. If the volume is not associated with a specific zone, the attribute is a number, otherwise it is an object with the following format:

| Property | Type   | Description               |
|----------|--------|---------------------------|
| `volume` | Number | The absolute volume level |
| `zone`   | Number | The associated zone       |

#### Relative Volume
Extracts the relative volume step from the response. Depending on wether a specific or all zones have been requested by the command, the result is either a single attribute or an array. If the volume is not associated with a specific zone, the attribute is a number, otherwise it is an object with the following format:

| Property | Type   | Description              |
|----------|--------|--------------------------|
| `volume` | Number | The relative volume step |
| `zone`   | Number | The associated zone      |

#### Muted
Extracts the mute state from the response. Depending on wether a specific or all zones have been requested by the command, the result is either a single attribute or an array. If the mute state is not associated with a specific zone, the attribute is a boolean, otherwise it is an object with the following format:

| Property | Type    | Description         |
|----------|---------|---------------------|
| `muted`  | Boolean | The mute state      |
| `zone`   | Number  | The associated zone |

#### Source
Extracts information about the active source from the response. The result is an object with the following format:

| Property | Type   | Description                                             |
|----------|--------|---------------------------------------------------------|
| `scheme` | String | The source scheme                                       |
| `source` | String | The actual source pertaining to the scheme              |
| `port`   | Number | The port in case of an HDMI, video or line input source |
| `preset` | Number | The preset number in case of an FM radio source         |

For more information, please refer to the API specification of method [getPlayingContentInfo](https://developer.sony.com/develop/audio-control-api/documentation/api-reference#_getplayingcontentinfo_v1_2) and the documentation for [resource URIs](https://developer.sony.com/develop/audio-control-api/api-references/device-uri). You can also use the [getSchemeList](https://developer.sony.com/develop/audio-control-api/documentation/api-reference#_getschemelist_v1_0) API to retrieve a list of all schemes supported by the device.

#### Sound Settings
Extracts sound settings from the response. Depending on wether a specific or all sound settings have been requested by the command, the result is either a single attribute or an object with a property for each setting. The format depends on the type of sound setting, please refer to the API specification of method [getSoundSettings](https://developer.sony.com/develop/audio-control-api/api-references/api-overview-2#_getsoundsettings_v1_1) for details.

#### Speaker Settings
Extracts speaker settings from the response. Depending on wether a specific or all speaker settings have been requested by the command, the result is either a single attribute or an object with a property for each setting. The format depends on the type of speaker setting. Unfortunately the _getSpeakerSettings_ API is not officially documented but you can inspect the possible results by looking at the `candidate` properties of the full result data.

#### Playback Modes
Extracts playback mode settings from the response. Depending on wether a specific or all playback mode settings have been requested by the command, the result is either a single attribute or an object with a property for each setting. The format depends on the type of playback mode setting, please refer to the API specification of method [getPlaybackModeSettings](https://developer.sony.com/develop/audio-control-api/api-references/api-overview-2#_getplaybackmodesettings_v1_0) for details.

### Unfiltered Data
This selection allows you to access the complete raw response data coming from the device or parts of it.

| Selection | Type   | Description                                                                          |
|-----------|--------|--------------------------------------------------------------------------------------|
| all data  | Object | The complete data from the response, including all of the below parts as properties. |
| host      | String | The IP address of the device.                                                        |
| service   | String | The API service name.                                                                |
| method    | String | The API method name.                                                                 |
| version   | String | The API version number.                                                              |
| payload   | Object | The payload containing the result data of the response.                              |

**Note:** If the response does not contain result data (e.g., for APIs controlling the device like setPowerStatus), the payload object will be `null`. This is true also for the `payload` template variable and JSONata expression attribute (see below).

### Templating
The string input supports embedded templates to insert dynamic content into the text. The following template variables from the response data of the device are available:

| Variable  | Description |
|-----------|-------------|
| `host`    | The IP address of the device. |
| `service` | The API service name. |
| `method`  | The API method name. |
| `version` | The API version number. |
| `payload` | The payload containing the result data of the response. As this variable maps to an object, one of its nested properties that are convertible to string content should be referenced. |

The template variables can be processed and transformed in various ways based on the powerful syntax of the Nunjucks templating engine. For more information please refer to the [Nunjucks documentation](http://mozilla.github.io/nunjucks/templating.html).

##### Examples
Text containing the IP address of the device and the API of the response:
```
{{host}}/{{service}}.{{method}}@{{version}}
```
Example result:
```
192.168.1.42/system.getPowerStatus@1.1
```

Text containing the volume for the first zone (or the only output if zones are not supported by the device) of a response to the _getVolumeInformation_ API:
```
The current volume is {{payload[0].volume}}.
```
Example result:
```
The current volume is 14.
```

Text containing the volume as percentage value for the first zone (or the only output if zones are not supported by the device) of a response to the _getVolumeInformation_ API:
```
The current volume is {{(payload[0].volume/payload[0].maxVolume*100)|round}}%.
```
Example result:
```
The current volume is 28%.
```

### JSONata Expressions
With JSONata expressions, you can dynamically process the raw response data from the device and transform it into an arbitrary form as you need it. This allows you to create your own custom filters for the response data. The expressions have access to the following attributes from the original data:

| Attribute | Type   | Description                                             |
|-----------|--------|---------------------------------------------------------|
| `host`    | String | The IP address of the device.                           |
| `service` | String | The API service name.                                   |
| `method`  | String | The API method name.                                    |
| `version` | String | The API version number.                                 |
| `payload` | Object | The payload containing the result data of the response. |

Besides above attributes, you have the full power of JSONata expressions including access to context and environment variables. For more details, please refer to the [Node-RED documentation](https://nodered.org/docs/user-guide/messages) as well as the [JSONata documentation](https://docs.jsonata.org/overview.html).

If a certain condition is not met, you can return `undefined` from the expression which will prevent the rule from setting any content.

##### Examples
Expression to extract the power status from a response of the _getPowerStatus_ API, ensuring that the response comes from a matching call:
```javascript
(method = "getPowerStatus") ? (payload.status = "active") : undefined
```

Depending on the response, the result would be either `true`, `false` or `undefined`. In the latter case, the rule would be canceled.

Expression to extract the volume from a response of the _getVolumeInformation_ API, ensuring that the response comes from a matching call:
```javascript
(method = "getVolumeInformation") ? payload[0].volume : undefined
```

Depending on the response, the result would be a number or `undefined`. In the latter case, the rule would be canceled.


### Output Options
There are two checkbox options to further control the output behavior.

![Options](img/control_output_options.png)

#### Pass incoming messages on to the output
This option controls if the input message of the node should be passed on to the output. In this case the output of the property rules will be merged with the content from the input message whereat property rules take precedence over input message properties, i.e., property rules overwrite content of existing properties from the input message. If the option is deactivated, the output message will be assembled solely from the output of the property rules. If none of the rules produced any output, i.e., the output message would be empty, no message is sent.

##### Send message only if msg.payload has been set
The second option defines the behavior if an output message shall only be sent if `msg.payload` has been set by one of the property rules or if it should be always sent when a response comes from the device. Activate the checkbox if you for instance want to prevent a message from being sent in case a filter rule did not match the API of the response.
