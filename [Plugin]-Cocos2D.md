# Cocos2D plugin info

## Overview:
**Cocos2D** is a plugin which can automatically decrypt jsc/jsc2/luac files used by this engine and also unpack them if it detects that it's packed using gzip <br> <br>
Plugin UI is pretty straightforward: <br>
![image](https://user-images.githubusercontent.com/37783231/173271376-105038c9-056c-46c5-8541-4ed7a3b16440.png)

## Usage:
Using this plugin is pretty simple: you should provide it with 16-bytes long xxtea key and press "Decrypt JSC/JSC2/LUAC" button

## What can go wrong:
- xxtea key is not 16-bytes long
- xxtea key is incorrect
- selected file was encrypted using preambula (plugin can't work with that yet, but you can always remove preambula yourself!)
- selected file is not jsc/jsc2/luac file

## What to be improved (TODO):
- file re-encryption support
- preambula support