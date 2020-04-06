# YIO Remote API

There's a websocket based API for communicating with the remote, running on port 946(YIO). Mainly used by the web configurator tool and the YIO Dock.  

The API automatically starts on power up and is always running in the background. The API is stopped, before wifi is turned off and started, after wifi is turned on.  
Messages are sent in JSON format.


# Authentication

When a client connects, the remote sends a JSON message:

    {
        "type": "auth_required"
    }

The client needs to respond with:

    {
        "type": "auth",
        "token": <token>
    }

If you don't provide a token or the token is invalid, you get an error message and the connection is terminated:

    {
        "type": "auth",
        "message": "Invalid token"
    }

or

    {
        "type": "auth",
        "message": "Token needed"
    }

After successful authentication the client is flagged to be able to communicate with the API, until the client is disconnected. Client needs to authenticate after reconnecting.

# Commands

# System
## Reboot remote
Command:

    {
        "type": "reboot"
    }

No response. The connection will be disconnected when the remote reboots.


## Shutdown remote
Command:

    {
        "type": "shutdown"
    }

No response. The connection will be disconnected when the remote shuts down.


# Configuration
## Get configuration (the whole configuration)
Command:

    {
        "id": 1,
        "type": "get_config"
    }

Response:

    {
        "id": 1,
        "success": true,
        "type": "result",
        "config": <config>
    }

The whole config as json.


## Set configuration (the whole configuration)
Command:

    {
        "id": 18,
        "type": "set_config",
        "config": <config>
    }

The whole config as json.

Response on success:

    {
        "id": 18,
        "success": true,
        "type": "result",
    }

Response on failure:

    {
        "id": 18,
        "success": false,
        "type": "result",
    }

Setting a new config will reload the UI, but won't add entities or integrations to the memory databases.


# Integrations
## Discover integrations on the network
Scans for all supported integrations.

## Discover one specific integration on the network
Scans for one specific integration.


## Get supported integrations (list of supported integrations)
Command:

    {
        "id": 22,
        "type": "get_supported_integrations"
    }

Response on success:

    {
        "id": 22,
        "success": true,
        "type": "result",
        "supported_integrations": [
            "homeassistant",
            "homey",
            "spotify"
        ]
    }

Response on failure:

    {
        "id": 22,
        "success": false,
        "type": "result"
    }


## Get loaded integrations (list of loaded integrations)
Returns the integrations loaded by the remote from the configuration.

Command:

    {
        "id": 22,
        "type": "get_loaded_integrations"
    }

Response on success:

    {
        "id": 22,
        "success": true,
        "type": "result",
        "loaded_integrations": [
            "homeassistant",
            "spotify"
        ]
    }

Response on failure:

    {
        "id": 22,
        "success": false,
        "type": "result"
    }


## Get data required to set up an integration
Returns the data required to set up an integration.

Command:

    {
        "id": 22,
        "type": "get_integration_setup_data"
    }

Response on success:

    {
        "id": 22,
        "success": true,
        "type": "result",
        "data": {
            "ip": "",
            "token", ""
        }
    }

Returns a json with all required data fields for the integration. If no data is required, returns and empty object.

Response on failure:

    {
        "id": 22,
        "success": false,
        "type": "result"
    }


## Add integration
Add a new integration to the config file and load it to the memory database

Command:

    {
        "id": 22,
        "type": "add_integration",
        "config": {
            "type": "homeassistant",
            "id": "homeassistant_pro",
            "friendly_name": "My Home Assistant Server",
            "data": {
                "ip": "192.168.0.2",
                "token": "832748hfjkdfu21ytr79218ohfi2"
            }
        }
    }

`type` is the type of integration from supported integrations.
`id` a unique id
`friendly_name` how the integration should show up on the UI
`data` required data fields to configure the integration

Response on success:

    {
        "id": 22,
        "success": true,
        "type": "result"
    }

Response on failure:

    {
        "id": 22,
        "success": false,
        "type": "result"
    }


## Remove integration
Remove an integration from the config file and the memory database

Command:

    {
        "id": 22,
        "type": "remove_integration",
        "integration_id": "homeassistant_pro"
    }

`integration_id` is the unique id of the integration

Response on success:

    {
        "id": 22,
        "success": true,
        "type": "result"
    }

Response on failure:

    {
        "id": 22,
        "success": false,
        "type": "result"
    }