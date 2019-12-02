# Entities

Entities are the central interface objects between the *integrations* and the YIO-Remote UI.

They can be accessed by the *integrations* DLLs/shared libraries using interfaces. On the other side they are designed to be used comfortably by the YIO-Remote QML based UI.
**Integrations** are something like drivers connecting smart home hubs, media servers...

The sources are in the *sources/entities* subtree.

* The **Entities** container is used as anchor to get all the entity objects
* The **Entity** object is the base class for all concrete entity objects. An entity is identified by **entity_id**.
* The "concrete" entity objects derived from *entity*, like **Light**, **Blind**, ... 


## Entities container

* in QML it is installed as context property **"entities"**
* in C++ you get it using *Entities::getInstance()*
* Integrations get the entities interface **EntitiesInterface** in their create function.

#### Functions provided by EntitiesInterface 


    // get entites by type
    QList<EntityInterface *>    getByType           (const QString& type);

    // get entites by area
    QList<EntityInterface *>    getByArea           (const QString& area);

    // get entities by integration
    QList<EntityInterface *>    getByIntegration    (const QString& integration);

    // update an entity's attributes
    void                        update              (const QString& entity_id, const QVariantMap& attributes);

    // get entity interface by entity_id
    EntityInterface*            getEntityInterface  (const QString& entity_id);

#### Properties available in QML
    QList<QObject*> list                           // all entity objects
    QStringList     supported_entities             // supported entity types (light, blind)
    QStringList     supported_entities_translation // supported translations
    QStringList     loaded_entities                // all entity_ids
    QList<QObject*> mediaplayersPlaying            // playing mediaplayer entities

#### Additional functions available in QML

    void            load                           // load entities from config.json
    QObject*        get                            // get entity object by entity_id
    void            add                            // add a loaded entity, assign its integration 
    void            addLoadedEntity                // add a loaded entities id
    QString         getSupportedEntityTranslation  // get the supported translation

## Generic entity object

The generic **entity** object implements a featurs common for all types of entities. 
It is the base class of "concrete" entity objects like *light*, *blind*, *mediaplayer', ..

* For the *integrations* **EntityInterface** is used to access the entity. You get it using
*entitiesInterface->getEntityInterface(entityId)* 
* in QML it is accessed using *entities.get(enityId)*
* The generic **entity** objects contains 

#### Functions provided by EntityInterface

Access to the **generic attributes** from config.json

    QString         type();                 // light, blind, ...
    QString         area();                 // room name
    QString         friendly_name();        // name used in UI
    QString         entity_id();            // unique id
    QString         integration();          // integration name
    QObject*        integrationObj();       // integration object
    QStringList     supported_features();   // list of supported features

    bool            isSupported(const QString& feature);

Handling of **favorite** feature

    // favorite state (can be changed by the UI)
    bool            favorite();
    void            setFavorite(bool value);

**State** is an attribute common for all entity types. It is represented by an **enum** (ON, OFF, OPEN ...) defined by the "concrete" entity type.
Instead of the integer **enum** also the text can be used.  

    int             state();
    bool            setState(int value);
    QString         stateText();            // state as text
    bool            setStateText(const QString& stateText);
    bool            isOn();                 // common state interpretation
    bool            supportsOn();           // entity has no on state 
    void            turnOn();               // common **ON** command
    void            turnOff();              // common **OFF** command

Update **entity** attributes (STATE, BRIGHTNESS, POSITION ...). The attribute index as **enum** is defined by "concrete" entity type.
But there is also a conversion beetwen attribute name as text and index. 
Update of attributes is by attribute index or name. A set of attributes can be applied using a map of named attributes.
The fasted method is of course update by index.

    bool            update              (const QVariantMap& attributes);
    bool            updateAttrByName    (const QString& attrName, const QVariant& value);
    bool            updateAttrByIndex   (int attrIndex, const QVariant& value);
    QString         getAttrName         (int attrIndex);
    int             getAttrIndex        (const QString& attrName);

Every "concrete" entity type has a specific interface (LightInterface ...) which can be used to access the entity specific attributes.

    void*           getSpecificInterface()     // LightInterface, ... 

#### Additional properties available in QML

    QStringList    allAttributes
    QStringList    allStates

#### Additional functions available in QML

    // Generic command to integration
    void           command (const QString &command, const QVariant& param);

    // get the data of an entity to save in config.json
    Q_INVOKABLE QVariantMap     getDataToSave       ();

## Concrete entity objects

A concrete entity object like **Light** (lets use the "light" as example) derives from **Entity**. 
Its interface **LightInterface** contains access to the specific attributes for the *integrations*. 
The same include file also contains the enums for the attributes (=attributeIndex) and states. 
It was neccessary to hold the enum definitions in a separate class to use Qt's metadata based conversion of enums 
between enum integer and text. And to make the enums evailable in QML.

### Light entity

    state enum :          OFF = 0, ON = 1
    attributes enum :     STATE, BRIGHTNESS, COLOR, COLORTEMP
    specific attributes : brightness, color, colorTemp

Specific commands available in QML

    void setBrightness    (int value);
    void setColor         (QColor value);
    void setColorTemp     (int value);

### Blind entity

    state enum :          OPEN = 0, CLOSED = 1
    attributes enum :     STATE, POSITION
    specific attributes : position

Specific commands available in QML

    void close();
    void open();
    void stop();
    void setPosition(int value);

### Remote entity

This entity is used to replace IR remote controls. They have no attributes, only commands.

Specific commands available in QML

    // transport and media controls
    void play();
    void pause();
    void playToggle();
    void stop();
    void forward();
    void backward();
    void next();
    void previous();
    void info();
    void recordings();
    void record();
    void live();

    // navigation
    void cursorUp();
    void cursorDown();
    void cursorLeft();
    void cursorRight();
    void cursorOK();
    void back();
    void home();
    void menu();
    void exit();
    void app();

    // power commands
    void powerOn();
    void powerOff();
    void powerToggle();

    // tuner commands
    void channelUp();
    void channelDown();
    void channelSearch();
    void toFavorite();
    void guide();

    // volume commands
    void volumeUp();
    void volumeDown();
    void muteToggle();

### MediaPlayer entity

    state enum :          OFF = 0, ON = 1, IDLE = 2, PLAYING = 3 
    attributes enum :     STATE, SOURCE, VOLUME, MUTED, MEDIATYPE, MEDIATITLE, MEDIAARTIST, MEDIAIMAGE
    specific attributes : source, volume, muted, mediaType, mediaTitle, mediaArtist, mediaImage

Specific commands available in QML

    void play();
    void pause();
    void stop();
    void previous();
    void next();
    void setVolume(int value);
    void volumeUp();
    void volumeDown();

extensions for media browsing

    // browse item_key, "TOP", "BACK", "PLAY"
    void browse (QString command);                                   

    // command PLAY, QUEUE, SHUFFLE, RADIO
    void playMedia (const QString& command, const QString& itemKey); 

    // Search
    void search (const QString& searchText, const QString& itemKey); 

Mediaplayer uses **Qt's** *QAbstractListModel* to deliver browse results.
The model is delivered to the remote using the function

    void setModel(QObject* model);

A list item consists of

    QString item_key;         // unique key 
    QString title;            // like artist, ...
    QString sub_title;        // like album, ..
    QString image_url;        // album art
    QString input_prompt;     // for searchable items

The browse result also contains a header

    QString type;             // type of browse result (Artists, Albums, Tracks ...)
    QString title;            // artist name ...
    int     level;            // hierarchy level

and a list of play commands which can be applied to the list items

    QStringList playCommands; // PLAY, SHUFFLE, RADIO

### Weather entity

    state enum :          OFFLINE = 0, ONLINE = 1
    attributes enum :     STATE, CURRENT, FORECAST
    specific attributes : current, forecast

Current is a structure of weatherdata, forecast is a list of up to 5 such structures.

A structure contains

    QString     date;         // Short name of the day
    QString     description;  // Short weather description "mostly cloudy"
    QString     imageurl;     // Icon url
    QString     temp;         // Current, min, max of the day temperature including unit
    QString     rain;         // Rain in  mm
    QString     snow;         // snow in mm
    QString     wind;         // wind in km/h
    QString     humidity;     // humidity in %
    
    The value strings contains the values including unit (°C). 

## Code samples

#### Integration code snippets

    #include "../remote-software/sources/entities/entitiesinterface.h"
    #include "../remote-software/sources/entities/entityinterface.h"

    // entities from setup
    m_entities = qobject_cast<EntitiesInterface *> (entities);
    EntityInterface* entity = m_entities->getEntityInterface("SomfyShutter|Left");

    // set state and attribute using state text and attribute text
    entity->setStateText("CLOSED");
    entity->updateAttrByName("position", 77);
    
    // set attribute using index 
    int index = entity->getAttrIndex("position");
    entity->updateAttrByIndex(index, 66);

Using "concrete" interface

    #include "../remote-software/sources/entities/blindinterface.h"

    BlindInterface* blind = static_cast<BlindInterface*>(entity->getSpecificInterface());
    // set state
    entity->setState(BlindDef::CLOSED);
    // or
    entity->updateAttrByIndex(BlindDef::STATE, BlindDef::CLOSED);

    // get current position
    pos = blind->position();
    // set position
    entity->updateAttrByIndex(BlindDef::POSITION, 88);
   

#### Using concrete entity enums in QML

To use the enums the registered object must be imported :

    import Entity.MediaPlayer 1.0
 
    if (obj.state == MediaPlayer.PLAYING) {
    ...
    }
