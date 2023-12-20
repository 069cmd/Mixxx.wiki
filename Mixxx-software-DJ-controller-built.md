***
# 
***
# Ressourcen
[Handbuch V2.3](https://manual.mixxx.org/2.3/de/chapters/introduction) [Mixxx Forum](https://mixxx.discourse.group/)
***
## Kommandozeilenbefehle

Default Startmodus: C:\Programme\Mixxx\mixxx --developer --controllerDebug

_--resourcePath PATH_

Top-level directory where Mixxx will look for its resource files such as MIDI mappings, overriding the default installation location.

_--settingsPath PATH_

Top-level directory where Mixxx will look for user settings files such as the library database and preferences configuration file.

_--controllerDebug_

Log all controller data Mixxx sends and receives as well as scripts it loads.

_--developer_

Enable developer mode. Includes extra logs, stats on performance and the Developer tools menu as well as tooltips and logs useful for skin developers.

_--safeMode_

Disable OpenGL widgets (scrolling waveforms, spinnies) to work around GPU driver bugs. If Mixxx is crashing on startup, try using this.  

• Automatically loads empty waveforms • Disables spinning vinyl widgets • Disables synchronization polling • Doesn’t open controllers by default

_--locale LOCALE_

Use a custom locale for loading translations (e.g fr)  
