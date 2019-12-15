Integrations are the interface between YIO-remote and the outside world.
Using the "smarthome - typical" openHAB integration as example the necessary pieces of an integration are explained.

## The plugin class - instance factory
 The plugin class is used to setup an integration. Its **create** function is used to create one or more integration instances. An integration should support categorized logging, which can be controlled from outside to adjust the log levels using **setLogEnabled** function. A reference of the *_log* object must be propagated to the integration instances.

    class OpenHABPlugin : public PluginInterface
    {
        Q_OBJECT
        Q_PLUGIN_METADATA(IID "YIO.PluginInterface" FILE "openhab.json")
        Q_INTERFACES(PluginInterface)
    public:
        explicit OpenHABPlugin (QObject* parent = nullptr) :
            _log("openhab")
        {
            Q_UNUSED(parent)
        }
        virtual ~OpenHABPlugin () override
        {}
        void        create         (const QVariantMap& config, QObject *entities, QObject *notifications, QObject* api,
                                    QObject *configObj) override;
        void        setLogEnabled  (QtMsgType msgType, bool enable) override
        {
            _log.setEnabled(msgType, enable);
        }
    private:
        QLoggingCategory    _log;
    };
