### Can I update the Dock Firmware manually?

Yes, you need to compile or download a new dock firmware image. Then use `curl` to push the firmware to the dock with the following command:

    curl -F "file=@firmware.bin" http://<Dock IP>/update

You can also use [ESPHome-Flasher](https://github.com/esphome/esphome-flasher) to update the firmware via USB.

### How can I change the timezone or set the time manually?

At the moment you can only set the timezone or current time in a ssh shell with the following commands:
- Time zone:
  - List timezones: `timedatectl list-timezones`
  - Set timezone example: `timedatectl set-timezone America/Los_Angeles`
- Date and time:
  - Show current time: `timedatectl`  
     Note: NTP is currently not integrated in systemd, that's why it's showing n/a. This will be changed in a future remote-os update.  
     But there's ntpd running which synchronizes the time.
  - Set date and time: `timedatectl set-time YYYY-MM-DD HH:MM:SS`  
     Example: `timedatectl set-time '2020-09-08 03:19:00'`
