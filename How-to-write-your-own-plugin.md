# Interested in contributing by writing your own custom plugins?

### 1. Booting up
This article will guide you through whole process, so you (hopefully) understand all the magic hidden behind plugin manager and plugins for A:RE in general
<br><br>
First of all, let's have a look at how plugins manager parsing plugin and how it decides if it valid or not: <br>

in [`plugins.py`](https://github.com/h4rdee/a-re-android/blob/main/plugins.py) we have 2 classes: <br>
- [`Plugin`](https://github.com/h4rdee/a-re-android/blob/0f4495f047be0f4a4cf3ea533746abff2e250532/plugins.py#L8), which is basically a wrapper of json plugin config <br>
- [`PluginsManager`](https://github.com/h4rdee/a-re-android/blob/0f4495f047be0f4a4cf3ea533746abff2e250532/plugins.py#L71) which is doing important stuff:
    - [walking through all potential plugins](https://github.com/h4rdee/a-re-android/blob/0f4495f047be0f4a4cf3ea533746abff2e250532/plugins.py#L80)
    - [checks if it's valid or not](https://github.com/h4rdee/a-re-android/blob/0f4495f047be0f4a4cf3ea533746abff2e250532/plugins.py#L85) 
    - and finally, [calling plugins `__init__` routine](https://github.com/h4rdee/a-re-android/blob/5d713e13441f81d1086e2ae24f35c20f32e433be/plugins.py#L66)

So in order to make your plugin visible to A:RE you basically have to do 3 things, which we will look at by making example plugin:
- Making a plugin folder in `/plugins/your_awesome_plugin`
- Making a plugin entry file: `/plugins/your_awesome_plugin/entry.py`
- Making a json config for your plugin in this exact folder: `/plugins/your_awesone_plugin/config.json` <br><br>
Json config should be written as followed:
```json
{
    "plugin_name": "Your awesome plugin name",
    "plugin_desc": "This plugin does some awesome things",
    "plugin_author": "Username",
    "plugin_doc": "Documentation link (if there's any documentation) in url-schema format (https://example.com/)",
    "plugin_entry": "entry.py (should point to actual file where plugins `__init__` will be called)",
    "plugin_ver": {
        "major": 1,
        "minor": 0
    }
}
```
--------------------------------------------------------------------------------------------
### 2. Our first actual plugin
So, let's try to create `hello-world` plugin:
1. I'm making a new subfolder in `plugins` folder, called `hello-world` <br>
![image](https://user-images.githubusercontent.com/37783231/173292882-ebc577ec-ec08-42df-b15f-5f0bef5a09bc.png)
2. In this folder i'm making plugin config (`config.json`) and entry file (`hello.py`): <br><br>
`config.json`: <br>
```json
{
    "plugin_name": "HelloWorld",
    "plugin_desc": "This plugin does nothing special",
    "plugin_author": "hardee",
    "plugin_doc": "https://github.com/h4rdee/a-re-android/wiki/How-to-write-your-own-plugin",
    "plugin_entry": "hello.py",
    "plugin_ver": {
        "major": 1,
        "minor": 0
    }
}
```
<br>`hello.py`:<br>
```py
class HelloWorldPlugin:
    def __init__(self, plugin_obj, gui):
        self.load()

    def load(self) -> None:
        pass


def __init__(plugin_obj, gui) -> None:
    plugin = HelloWorldPlugin(plugin_obj, gui)
```
--------------------------------------------------------------------------------------------
### 3. Enhancing our plugin!
That's already enough for plugins manager to locate and validate this plugin, but can we add some actual functionality? <br>
We can use [`GUI`](https://github.com/h4rdee/a-re-android/blob/main/gui.py), [`Logger`](https://github.com/h4rdee/a-re-android/blob/main/logger.py) and [`Plugin info from config`](https://github.com/h4rdee/a-re-android/blob/0f4495f047be0f4a4cf3ea533746abff2e250532/plugins.py#L8) to do so! <br>
Let's try to make a button which will print 'Hi!' to a logger box and also add a documentation link from our json config: <br>
```py
import webbrowser # so we can open new browser tab with plugin docs

class HelloWorldPlugin:
    def __init__(self, plugin_obj, gui):
        self.logger = gui.get_logger() # save our logger instance for future use
        self.plugin_obj = plugin_obj # save our plugin_obj to get docs url from it later
        self.gui = gui # let's use that gui to draw some widgets (button in our case)
        self.ui_root = gui.get_plugins_tab_bar() # and obv we want to keep our own drawing surface
        self.load() # after everything saved, let's try to accomplish what we want ('Hi!' to logger via button click)

    def say_hi(self) -> None: # define our button's callback
        self.logger.plugin( # 'plugin' is a special logger call, which will use unique log color to indicate
                            # that message came from a plugin. you can use .info() .warning() .error() etc just fine
                            # but it's STRONGLY recommended to use .plugin() in all cases
            f'[+] [{self.plugin_obj.get_plugin_name()}] Hi!\n' # here we using 'plugin_obj' which is Plugin class from plugins.py 
                                                               # this 'plugin_obj' contains everything that you have in config.json
        )

    def load(self) -> None:
        self.logger.plugin(
            f'[>] [{self.plugin_obj.get_plugin_name()}] Initializing GUI\n'
        )

        self.gui.create_link( # here we using our GUI access to create 'link' widget!
            self.ui_root, 21, 90, 
            self.plugin_obj.get_plugin_documentation_link(),
            lambda c: webbrowser.open_new_tab( # here we using lambda function as a callback
                                               # you can use non-anonymous functions if you wish however
                self.plugin_obj.get_plugin_documentation_link()
            )
        )

        self.gui.create_button( # here we using our GUI access to create 'Say hi!' button with plugins class member as a callback
            self.ui_root, 20, 110, 
            "Say hi!", self.say_hi, 172, 30
        )


def __init__(plugin_obj, gui) -> None:
    plugin = HelloWorldPlugin(plugin_obj, gui)
```
--------------------------------------------------------------------------------------------
### 4. And that's what we got! <br>
![image](https://user-images.githubusercontent.com/37783231/173296445-530e7eea-d54f-4bf4-a8d6-b3f0102a8f91.png)
