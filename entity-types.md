# Entity types
These are the various entity types currently supported in YIO remote. An entity is a representation fo a physical device, for example a light.

## Entities class
Entities stored in a globally accessable object called `entities`.
More documentation on this will follow.

## Currenly supported entity type(s):
["blind", "light", "media_player", "remote"]

Supported entity types are represented in the `entities.h` file in the `QStringList m_supported_entities` variable and their strings for translation in the `QStringList m_supported_entities_translation` variable. Please make sure to update both variables when adding new supported entity types.
