> this is translation of Korean document. I am not good at English. Grammar can be incorrect!
> correction is thank you.

# How to use this software
> *Some people do not use program because there is no manual. I don't want that!*


This is simple explanation of PositionWriter 2.0. This document has 3 steps. They are UI, shortcuts, and other things.

## UI
PositionWriter has 3 frames. They are led editor, keySound editor, settings and they can found on right of window.

### KeyLED

At first, there is nothing in led editor, you can load led file with dragging file from file explorer. Saving action overwrites loaded file. But if no file loaded(or no file exists in save path), new file will created.
Defsult save path is `GlobalPath(Documents/PositionWriter)/Led_saved` .

![led editor](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu1_en.png)

Users can enter led commands by pressing buttons.
Users can select 3 input modes.(in settings, there are 4 modes but one is autoPlay, so excluded.)
input modes work like this : 
* `default input` (autoInput)
  1. normally, it prints `on [y] [x] [html]` or `on [y] [x] auto [velocity]`.
  2. if `on` exists on same frame, delete that on command.
  3. if `on` exists before delay, prints `off` .
  4. if 'off' exists on same frame, if that color is same with color before off, print `off`. else `off` will be deleted and `on` will be printed.
* `1.x input` (manualInput) - this is input mode for PositionWriter 1.4
  * prints `y x` on pressing pad button.
  * you can print `on` , `off` , `delay` commands with default print shortcuts like o, f, d. (these shortcuts only can be used in manualInput, but you can modify it.)
* `right off mode`
  * prints `on` command on left click
  * prints `off` command on right click

this input modes seems like very complicated, but it removes duplication. if you want to add input modes, just tell to me.
(and for now, there is no way to print `on y x html vel` command without using text editor. if you have an idea, tell me.)

Velocity and html color selector looks like this.

![veloity selector](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu2_en.png) ![html color selector](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu3_en.png)

You can only select one color in two selectors.

If you don't like these or if you have to enter other commands like delay, you can use text editor.

![text editor](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu4_en.png)

In find replace, you have to enter line change with `\n` ,back slash with `\\` like programming language string literals. 
If calculating search is active, you have to enter `[` and `]` with `\[` and `\]` too.

In calculating search, you can capture numbers with `[]` . I  put this instead of regex because regex is too complicated for this program I think...
Capture area on find textbox requires boolean value and replace textbox requres integer values.  
You can use operators like `+` `-` `*` `/` `%` (integer->integer) `>` `<` `>=` `<=` (integer->boolean) `&&` `||` (boolean->boolean) `==` (integer->integer or boolean->boolean)<br>
and you can use parenthesis and `?:` (tenary operator, `boolean?integer:integer` ).
Operator priority is same with c language.<br>
Capture area on find can make new variables which contains captured value, and you can use them in replace. (one variable per capture area and it is required.)
In replace, you can also use `index` and `frame` variable, those mean "what is this replace index" and "frame number of capturing area" and starts with 0.<br>
For example, replacing `on [y>0] [x>0] auto [c>=0]` with `on [x] [y] auto [c]` makes led reverse with y=x(looks like y=-x - its coordinates are different).

For now, you cannot capture hex numbers...

Text editor is always synchronized with pad buttons, if two are not same that is bug. please tell me. you can solve this in temporary way - cutting and pasting all text.

Next is frame controls.

![frame controls](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu5_en.png)

If you enable "Input in frame", pressing pad buttons prints command in frame slider's position. If you have 3 frames but frame slider is in first frame, your input will printed in line before first delay.

In frame slider, you can edit loop with mouse right click. Dragging mouse makes loop, and if you change direction in middle of dragging and pass first clicked position, loop will be removed. (explanation is so complicated...just try it.)

Upper half of "last modified position" means "start in cursor" else means "auto stop".
If "start in cursor" is enabled, playing will be started in cursor position.
If "auto stop" is enabled, frame slider returns back to "last modified position", you can also use `Stop(p)` shortcut to do that if auto stop is not enabled.

Play button also do pause. you can use "Rewind(r)" key to not pause and play again from start."

You can print content of custom print button with `PrintQ (Q)` and `PrintE (E)` . To set their content, you can select and press `RegisterQ (Ctrl+Q)` and `RegisterE (Ctrl+E)` .

In status bar, it shows events like save and error messages,

![status bar](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu6_en.png)

you can see other errors with clicking line which error is occurred.

### KeySound

PositionWriter is originally led editor, so keySound is not that well supported...(I think.) but keySound is required in unipack, so I made it.  
You cam load unipack keySound by drag and dropping unipack folder into keySound editor.

![keySound editor](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu7_en.png)

Sound and led list shows assigned sound files and led files of current selected button. (led file name does not have to be like `c y x loop` ).

You can add sound and led files into button. you can select from built in fileview, or also can drag and drop from file explorer. But if you drag multiple files from file explorer, its order is not be preserved.<br>
(I don't know why...If you know, tell me. it is java awt DropListener.)<br>

You can double click and play sounds in built in fileview, and can play sounds and leds in sound and led list too.
If you double click with right button on led list, that led will be loaded in led editor. It will not save previous led file automatically!(you have to save with `Save(Ctrl+S)` key.
You can reload edited leds with pressing reload button.

![sounds and leds added](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu8_en.png)

You can select pad button without playing it with right click.

Pressing chain buttons resets multi mapping indexes.

![loop number edit](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu9_en.png)

You can edit loop numbers with selecting file in sound and led list. loop number 0 plays sound or led when only you pressing the button.

### Settings

![Settings](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu10_en.png)

If auto reload is enabled, unipack which you edited last time will be reopened.

If ignore mc is enabled, PositionWriter will read unitor commands. Some of commands can be executed in keySound editor.
<br>[see supported commands](https://github.com/EX867/PositionWriter/wiki/Commands)

After editing ButtonX or ButtonY or Chain, you have to press reload button on settings.

Midi device scan button is test function now. For now, you can only input with midi devices and its mapping will be done with coefficient values in `Midi.xml` . Its formula is `(MidiScale*(data-MidiStart)%MidiInterval,MidiScale*(data-MidiStart)/MidiInterval` ,data is input midi number.<br>
~~I have no launchpad so I can't test it with launchpad.~~

### Other frames you can see

* **Title edit window**

![Title edit window](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu11_en.png)

just edit, and close.

* **ffmpeg converter**

![ffmpeg converter](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu14_en.png)

It is just simple ui for ffmpeg audio.
You can add files by drag and dropping from file explorer, double click to remove.

* **Unipack mc converter**

![mc converter](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu12_en.png)

Converter between Unitor mc unipack and 10x10 pad for unipad(and PositionWriter).
line containing errors are not be converted well.
**beta 4 may have big error on here. I need test...**

* **Log window**

![Log window](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu13_en.png)

If error has occurred, this have to appear... if not, program has a bug!
This window also appear when convert things start.

* **Key edit**

![Key edit](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu15_en.png)

In settings, you can edit shortcuts with this. that square is totally normal. Processing recognizes `Ctrl+key` and 'key` different.

* **Skin builder**

![Skin builder](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu16_en.png)

You can add images by drag and dropping image files into image boxes. Preview is not perfect, but it tells you how it looks like after build.<br>
`android.jar` is required in skin builder. default path of it is `GlobalPath/External` and you can change it at `Path.xml` . If you installed sdk on your computer, copy android.jar from sdk and paste it to here, else just search it on google.<br>
Or you can just drag and drop android.jar into PositionWriter's settings window.
<br>
**I don't know if jdk is required...test needed...**

* **Projects window**

In current version(v2.0.0-4b), this is disabled because there is too much errors. I will add it later.  
This is uncloud service for unitor, uploading and downloading unipack from unitor server.


## Default shortcuts

Keys not containing `Ctrl` not works when text editor is on focus. pressing `ResetFocus (Ctrl+T)` removes focus from text editor without pressing mouse.<br>
*Shift+number shortcut from 1.4 is removed.*

* `SelectAll (Ctrl+A)`
* `Copy (Ctrl+C)`
* `Cut (Ctrl+X)`
* `Paste (Ctrl+V)`
* `Undo (Ctrl+Z)` : only works on led editor
* `Redo (Ctrl+Y)` : only works on led editor
* `RegisterQ (Ctrl+Q)` : Set content of `PrintQ` custom print button to selected area.
* `RegisterR (Ctrl+E)` : Set content of `PrintE` custom print button to selected area.
* `Save (Ctrl+S)` : overwrites original file.
* `Export keyLED (Ctrl+Shift+S)` : Removes PositionWriter only commands and save to new file.
* `Export keySound (Ctrl+Shift+S)` : Make unipack in keySound editor. Led files will copied and renamed to unipad led format and all sounds are copied to sounds folder. This also removes PositionWriter only commands.
* `TransportL (Shift+.)` : move frame slider one frame left.
* `TransportR (Shift+,)(Tab)` : move frame slider one frame right.
* `Play (Space)(Ctrl+Space)` : play or pause led.
* `Rewind (R)` : play led from start.
* `Stop(P)` : move frame slider to last modified position.
* `Loop (L)(Ctrl+L)` : toggle loop
* `OpenFind (Ctrl+F)` : toggle find replace window
* `ResetFocus (Ctrl+T)`
* `PrintQ (Q)` : prints `PrintQ` custom print button content
* `PrintE (E)` : prints `PrintE` custom print button content
* `StartFromCursor (Ctrl+1)` : toggle start from cursor
* `AutoStop (Ctrl+2)` : toggle auto stop
* `AutoInputUp (W)` : move color select cursor up.
* `AutoInputDown (S)` : move color select cursor down.
* `AutoInputLeft (A)` : move color select cursor left.
* `AutoInputRight (D)` : move color select cursor right.
* `KeySoundClear (Ctrl+P)` : stops led and sound playing in keySound editor

## Else

* **How to add shortcut**

You can add custom "fixed content print" keys like `on(o)` and `off(f)` .
Add `external` element in `Shortcuts.xml` and increase id about 1.
Modifiable options :
 
  * `content of tag` : print key's name (If two of them are same, it will be read as same command.)
  * `textEditor` : If this is `true` , key only works when text editor is focused. You can also set this to `false` (not text editor) or `neutra` l(always).
  * `mode` : You can select key's working mode, you can set this to `AutoInput` (default input), `ManualInput` (1.x input), `CyxMode` , and multiple working mode separated with `|` .
  * `text` : the content which will be printed when you press this key. You have to enter line change with `\n` , back slash with `\\` .
other options like `ctrl` , `shift` are recommended to edit inside of PositionWriter.

* **Loading settings**

Updating do not erase setting files, but if you uninstall it, settings file will be deleted too. If you don't want to delete it (or want to share your color schemes), store `Settings.xml` , `Colors.xml` , `Shortcuts.xml` , `Path.xml` in `Install path/PositionWriter_[bit]/data` in other place, and drag and drop to PositionWriter's settings window later. What are they is their names.

* **Midi.xml**

You can see how this is used in `AU.pde` . This feature will be improved with updates.

* **If you want to print led commands when pressing pad buttons**

make file named `jeonjehong` in GlobalPath.

* **PositionWriter's file structure**

You can edit `Path.xml`. elements except GlobalPath are all subdirectories of GlobalPath.

```
>GlobalPath (default Documents/PositionWriter)
ㅏ-->/Led_saved : default folder for leds.
ㅣ  ㄴ-->led files
ㅏ-->/KeySound_saved : default folder for keySounds.
ㅣ  ㄴ-->/keySound title
ㅣ     ㅏ-->info : this is same as normal unipack's info.
ㅣ     ㅏ-->keySound : sound files path.(Absolute)
ㅣ     ㅏ-->keyLED : led files path.(Absolute)
ㅣ     ㄴ-->.project : Project's other informations.(For now, there is only title.)
ㅏ-->/Projects : Saved unipacks folder
ㅣ  ㄴ-->/Unipack title
ㅣ     ㅏ-->info
ㅣ     ㅏ-->keySound
ㅣ     ㅏ-->/sounds
ㅣ     ㅏ-->/keyLED
ㅏ..>/Autosaved : autosaved led files
ㅏ..>/External : additional files
```

* **Key is not working**

Press `Ctrl` key and release it. then it can be work!

* **Some languages are not displayed in text editor**

Because of the font. copy ttf file which supports that language to `Install folder/data/fonts` and change its name to The160.ttf. I had to select small sized font.

## End

...Please report bugs and suggest new ideas...