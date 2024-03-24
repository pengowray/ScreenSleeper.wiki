# Creating a login for Mosquitto Broker in Home Assistant

If you're using ScreenSleeper with Mosquitto Broker you may wish to create a separate user to your Home Assistant user to reduce the vulnerability if your password is stolen. That is, if you're using ScreenSleeper with Mosquito Broker, create a unique username + password on your MQTT server (don't use your main Home Assistant login). The password for ScreenSleeper is stored in plaintext (and you have to edit the config json file to put it there).

**Home Assistant settings**

![image](https://github.com/pengowray/ScreenSleeper/assets/800133/852850b6-4b2a-4b84-8b88-7c841b5da417)

Example Mosquitto Broker yaml settings in Home Assistant:
```yaml
logins:
  - username: screensleeper
    password: yourchosenpassword
...
```

Set your password in `ScreenSleeper/mqttConfig.json` to match.