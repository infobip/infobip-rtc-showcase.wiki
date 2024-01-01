The Audio and Video Calls Showcase App demonstrates the use of the [Infobip RTC Android SDK](https://github.com/infobip/infobip-rtc-android). 
It highlights features like:

- making WebRTC calls (used to connect two WebRTC endpoints),
- making phone calls (used to call a phone number and connect it to a WebRTC endpoint),
- making room calls (used to join several endpoints to a single room),
- utilizing the camera video and screen sharing capabilities,
- managing the audio quality and the input/output audio devices,
- reconnecting when in a room call and the connection is interrupted, and more.

For developers seeking seamless integration, code samples are readily available in Kotlin for Android.

### 1. (Prerequisite) Running the Token App

The prerequisite to running any Showcase Apps is running the [Token App](https://github.com/infobip/infobip-rtc-showcase/tree/master/token), 
available in both Node.js and Java.

<details>
<summary>Token App - Node.js: Guidance</summary>

Create `config.json` file in the `./token/node` project directory, and fill it with data:

```
{  
  "HTTP_PORT": 8080,
  "INFOBIP_API_HOST": "api.infobip.com",
  "INFOBIP_RTC_TOKEN_PATH": "/webrtc/1/token",
  "INFOBIP_API_KEY": "YOUR_API_KEY"
}
```

Then in the `./token/node` project directory:

- install needed dependencies by running:

```shell
npm install
```

- start the application by running:

```shell
npm start
```
</details>

<details>
<summary>Token App - Java: Guidance</summary>

Export the `INFOBIP_API_KEY` environment variable and set it to your Infobip API key.

In the `./token/java` project directory, start the application by running:

```shell
mvn spring-boot:run
```
</details>

### 2. (Optional) Enabling the push notifications

> Note that the creation of the WebRTC push configuration is NOT required if your mobile app will only support making
> the outbound calls and is not expected to receive inbound calls.

In order to enable push notifications, it is necessary to create a WebRTC push configuration. For more information on
the creation of a push configuration, please refer to the
corresponding [API documentation](https://www.infobip.com/docs/api/channels/webrtc-calls/webrtc/save-push-configuration).

Once you have a push configuration `id`, make sure to edit the `Config.kt` file replacing the `PUSH_CONFIG_ID` with 
the correct one:

```
const val PUSH_CONFIG_ID = "YOUR_PUSH_CONFIG_ID"
```

Finally, add your `google-services.json` to the `./android/audio-and-video-calls/kotlin/app` folder to enable the 
receiving of notifications about incoming calls.

### 3. Running the Showcase Apps

You can run the Showcase App on an Android emulator.

There is known issue with receiving push notifications
for incoming calls on subsequent runs on emulator. To address this, it is recommended to wipe data on your emulator
before running the app again.

Alternatively, it is possible to run the Showcase App on a physical mobile device. In this case, please consult a
guide on [exposing the localhost endpoints to the public Internet using ngrok](Exposing-localhost-endpoints-using-ngrok). 