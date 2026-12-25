# murmur releases

Installers for **murmur**, local voice-to-text for Windows: hold a key, speak, and the text
lands in whatever app has focus. Speech is transcribed on your own PC.

Download the newest installer from [Releases](https://github.com/dizthewize/murmur-releases/releases/latest).

| Installer | For |
|---|---|
| `murmur-<version>-vulkan-x64-setup.exe` | a PC with a graphics card from AMD, NVIDIA or Intel. Much faster. |
| `murmur-<version>-cpu-x64-setup.exe` | any PC. Take this one if unsure. |

Running an installer over an older murmur keeps your settings, dictionary, history and
speech models. Once a version with **Settings → Check for updates** is installed, murmur can
update itself from here.

`latest.json` and the `.sig` files are what murmur reads to find an update and check that
it's genuine. You don't need to download them.

The source code isn't in this repository. murmur is MIT licensed; see [LICENSE](LICENSE).
