## Известные проблемы

1. Ошибка при запуске HomeBridge:

        ERROR LOADING PLUGIN homebridge-noolite:
        Error: Could not locate the bindings file. Tried:
        ...

    Необходимо перейти в папку плагина `node_modules/homebridge-noolite/node_modules/serialport` и выполнить следующую команду:

        $ node-gyp configure build