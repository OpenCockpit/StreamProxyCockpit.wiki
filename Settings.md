# Settings

## The setup screen

Open **StreamProxyCockpit - Setup** in the plugin menu.

| Setting | Meaning |
|---|---|
| **Log level** | The level of the debug messages of the proxy (expert setting). Set it to *DEBUG* to find a problem, and back to the default afterwards. See [Troubleshooting](Troubleshooting) |

## Whether a plugin uses the proxy

The decision is made by the plugin that provides the channels, not by StreamProxyCockpit. PlutoTVCockpit, RakutenTVCockpit and SamsungTVCockpit each have a setting **Stream proxy** in their own setup (on by default):

- **On:** the bouquet holds the lazy address of every channel. Channels are played and recorded through the proxy.
- **Off:** the bouquet holds the address of the stream itself, as it was before the stream proxy existed.

The bouquet of each setting is kept (`<bouquet>.tv.proxy` and `<bouquet>.tv.noproxy`), and `<bouquet>.tv` is always the one of the current setting. Changing the setting copies the stored bouquet over `<bouquet>.tv`. A bouquet that does not exist yet, or is older than the update interval (5 hours), is generated.

A lazy address that is still in a bouquet is resolved either way, so an old bouquet keeps working after the setting is switched off.
