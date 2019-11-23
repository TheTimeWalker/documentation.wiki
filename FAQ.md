### Can i Update the Dock Firmware manualy?

Yes, you need to compile or download a new dock firmware image. Then use Curl to push the firmware to the dock with the following command:

    curl -F "file=@firmware.bin" http://<Dock IP>/update