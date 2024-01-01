When running the chosen iOS/Android Showcase App on a physical mobile device, ensure it can access the prerequisite apps 
(Token App/Calls API App) that are running on your machine.

A convenient way to accomplish this is by utilizing a tool such as [ngrok](https://ngrok.com/). It enables you to expose your local 
port to the public Internet through a straightforward command:

```shell
ngrok http 8080
```

Afterward, you can access the publicly exposed endpoints from your physical mobile device by using the URL provided 
by ngrok.