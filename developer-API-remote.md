# YIO Remote API

There's a websocket based API for communicating with the remote, running on port 946(YIO). Mainly used by the web configurator tool and the YIO Dock.  
The API automatically starts on power up and is always running in the background. The API is stopped, before wifi is turned off and started, after wifi is turned on.  
Messages are sent in JSON format.


## Authentication

When a client connects, the remote sends a JSON message:

    {
        "type":"auth_required"
    }

The client needs to respond with:

    {
        "type":"auth",
        "token": "<token>"
    }

If you don't provide a token or the token is invalid, you get an error message and the connection is disconnected:

    {
        "type":"auth",
        "message": "Invalid token"
    }

or

    {
        "type":"auth",
        "message": "Token needed"
    }

After successful authentication the client is flagged to be able to communicate with the API, until the client is disconnected. Client needs to authenticate after reconnecting.

## Commands

### Get configuration
Command:

    {
        "type":"getconfig"
    }

Response:

    {
        "type":"config",
        "config":<config>
    }

Full config as json.


### Set configuration
Command:

    {
        "type":"setconfig",
        "config":<config>
    }

Response on success:

    {
        "success": true,
        "type":"setconfig"
    }

Response on failure:

    {
        "success": false,
        "type":"setconfig"
    }

Full config as json. If the config is not valid, it will reject it.


### Button simulation
Command:

    {
        "type":"button",
        "name":"top right",
        "action":"pressed"
    }

    {
        "type":"button",
        "name":"top right",
        "action":"released"
    }

Button names: "dpad up", "dpad down", "dpad left", "dpad right", "dpad middle", "top left", "top right", "bottom left", "bottom right", "volume up", "volume down", "channel up", "channel down"

No response.


### Get entities
Command:

    {
        "type":"getEntities",
        "integrationId":"homeassistant"
    }

Response on success:

    {
        "success": true,
        "type":"entities",
        "entities":<entities list>
    }

String list. Returns a list of entities.    

Response on failure:

    {
        "success": false,
        "type":"entities"
    }


### Get all integrations
Command:

    {
        "type":"getIntegrations"
    }

Response on success:

    {
        "success": true,
        "type":"integrations",
        "integrations":<integrations list>
    }

String list. Returns a list of integrations.    

Response on failure:

    {
        "success": false,
        "type":"integrations"
    }