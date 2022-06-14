# Cocos2D plugin info

## Overview
**Cocos2D** is a plugin which can automatically [`decrypt`](https://github.com/h4rdee/a-re-android/blob/c153017ce15d1c5154ecc4e4d35d6b9fea5f0049/plugins/cocos2d/cocos2d.py#L22) and [`encrypt`](https://github.com/h4rdee/a-re-android/blob/c153017ce15d1c5154ecc4e4d35d6b9fea5f0049/plugins/cocos2d/cocos2d.py#L108) jsc/jsc2/luac files used by this engine and also [`pack`](https://github.com/h4rdee/a-re-android/blob/c153017ce15d1c5154ecc4e4d35d6b9fea5f0049/plugins/cocos2d/cocos2d.py#L161) or [`unpack`](https://github.com/h4rdee/a-re-android/blob/c153017ce15d1c5154ecc4e4d35d6b9fea5f0049/plugins/cocos2d/cocos2d.py#L82) them if it detects that it's packed using gzip <br> <br>
Plugin UI is pretty straightforward: <br>
![image](https://user-images.githubusercontent.com/37783231/173279399-64dabc1a-a3a0-4121-ba2a-2ec5c4f7ea8d.png)

## Usage
Using this plugin is pretty simple: you should provide it with 16-bytes long xxtea key <br> and press **"Decrypt JSC/JSC2/LUAC"** button to decrypt a file or **"Encrypt JS/LUA"** to encrypt a file <br>
Plugin will ask if you want to pack a file before encrypting, if 'yes' selected, then it will g-zipify file with <br> compression level of 6 (might be changed to be adjustable thru UI in future) <br>
Plugin can also ask if you want it to uncompress decrypted file if it detects so, and will try to decrypt it for you

## What can go wrong
- xxtea key is not 16-bytes long
- xxtea key is incorrect
- selected file was encrypted using preamble (plugin can't work with that yet, but you can always remove preamble yourself!)
- selected file is not jsc/jsc2/luac file

## What to be improved (TODO)
- preamble support