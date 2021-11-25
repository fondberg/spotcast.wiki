# Description

Use this procedure if you where asked for a debug log or want to provid one for an issue. This guide is also useful if you want to debug the component yourself as it will teach you about:

- enabling the debug log
- finding the relevant part of the log

# Procedure

## Enabling debug log

1. In configuration.yaml for you HA add and attach those the relevant logs. 
Be sure to disable it later as it is quite noisy.
```
logger:
  default: info
  logs:
    custom_components.spotcast: debug
```

## Finding the relevant log

2. Reboot the home assistant instance
3. Go in configuration/logs
4. Click on 'Load full home assistant log'
5. Using ctrl+f in your browser search for 'spotcast'
6. Find the setup portion. ex:
