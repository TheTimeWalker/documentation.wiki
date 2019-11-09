There's a websocket based API for communicating with the dock, running on port 946(YIO) ws://<IP>:946. The API is used to configure the dock, let it know the remote needs charging, and for sending and receiving infrared signals.

Messages are sent in JSON format.

### Authentication
When a client connects, the remote sends a JSON message:

      {
        "type":"auth_required"
      }

The client needs to respond with:

      {
        "type":"auth",
        "token": "<token>"
      }

If you don't provide a token or the token is invalid, you get an error message:

      {
        "type":"auth",
        "message": "Invalid token"
      }

or

      {
        "type":"auth",
        "message": "Token needed"
      }

Default authentication token is "0"

      {
        "type":"auth",
        "token": "0"
      }

After successful authentication the client is flagged to be able to communicate with the API.

### API Commands

Configure dock friendly name:

      {
        "type":"dock",
        "command":"set_friendly_name",
        "friendly_name":"<Preffered Name>"
      }

Configure dock LED brightness:

      {
        "type":"dock",
        "command":"led_brightness_start",
        "brightness":100
      }

Stop LED animation:

      {
        "type":"dock",
        "command":"led_brightness_stop"
      }

Receive IR Signals:

      {
        "type":"dock",
        "command":"ir_receive_on"
      }

Stop receiving IR Signals:

      {
        "type":"dock",
        "command":"ir_receive_off"
      }

Send IR Signals:

      {
        "type":"dock",
        "command":"ir_send",
        "code":""
      }

      The code can either be comma seperated RAW signals or PRONTO Hex.

Reset dock configuration do default and reboot:

      {
        "type":"dock",
        "command":"reset"
      }

Inform the dock that the remote battery is low and needs charging (for LED indication)

      {
        "type":"dock",
        "command":"remote_lowbattery"
      }

Inform the dock that the remote battery is charged.

      {
        "type":"dock",
        "command":"remote_charged"
      }