The Data Channels Showcase App demonstrates the use of the [Infobip RTC Javascript SDK](https://github.com/infobip/infobip-rtc-js). 
It highlights features like:

- sending a text to one or all endpoints in a room call when a data channel is enabled, 
- receiving a (direct) text in a room call when a data channel is enabled,
- receiving a broadcast text in a room call when a data channel is enabled.

For developers seeking seamless integration, code samples are readily available in Angular, jQuery, and React.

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

### 2. Running the Showcase App

Ensure that [Node.js](https://nodejs.org/en/) is installed on your computer.

In the corresponding project directory:

- install needed dependencies by running:

```shell
npm install
```

- start the application by running:

```shell
npm start
```

Once the application is successfully running, access it by opening a localhost URL in your web browser. This URL will
show the application's user interface and functionality.

| jQuery                      | React                        | Angular                      |
|-----------------------------|------------------------------|------------------------------|
|[http://localhost:9000](http://localhost:9000) | [http://localhost:9010](http://localhost:9010) | [http://localhost:9020](http://localhost:9020) |
