## Interested in contributing by writing your own custom plugins?
This article will guide you through whole process, so you (hopefully) understand all the magic hidden behind plugin manager and plugins for A:RE in general
<br><br>
First of all, let's have a look at how plugins manager parsing plugin and how it decides if it valid or not: <br>

in [`plugins.py`](https://github.com/h4rdee/a-re-android/blob/main/plugins.py) we have 2 classes: <br>
- [`Plugin`](https://github.com/h4rdee/a-re-android/blob/0f4495f047be0f4a4cf3ea533746abff2e250532/plugins.py#L8), which is basically a wrapper of json plugin config <br>
- [`PluginsManager`](https://github.com/h4rdee/a-re-android/blob/0f4495f047be0f4a4cf3ea533746abff2e250532/plugins.py#L71) which is doing important stuff, [walking through all potential plugins](https://github.com/h4rdee/a-re-android/blob/0f4495f047be0f4a4cf3ea533746abff2e250532/plugins.py#L80) and [checks if it's valid or not](https://github.com/h4rdee/a-re-android/blob/0f4495f047be0f4a4cf3ea533746abff2e250532/plugins.py#L85)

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
<br><br>
So, let's try to create `hello-world` plugin:
1. I'm making a new subfolder in `plugins` folder, called `hello-world` <br>
![image](https://user-images.githubusercontent.com/37783231/173292882-ebc577ec-ec08-42df-b15f-5f0bef5a09bc.png)
2. In this folder i'm making plugin config (`config.json`) and entry file (`hello.py`):
