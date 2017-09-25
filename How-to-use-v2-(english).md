> this is translation of Korean document. I am not good at English. Grammar can be incorrect!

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

여기서부터는 좌출을 사용하다보면 만날 수 있는 다른 ui들에 대한 실명이다.

* **제목바꾸기창**

![제목바꾸기창](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu11_ko.png)

led와 키사운드창에 있는 제목바꾸기 버튼을 누르면 열수 있다. 제목을 입력한뒤 닫으면 적용된다.

* **ffmpeg 컨버터**

![ffmpeg 컨버터](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu14_ko.png)

파일을 추가하려면 파일탐색기에서 드래그앤 드롭 하면되고 제거하려면 더블클릭을 하면 된다.

* **유니팩 mc컨버터**

![mc컨버터](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu12_ko.png)

Mc팩과 10x10팩을 다른쪽으로 변환해준다. 오류가 있는 줄은 제대로 변환되지 않으니 주의.
변환모드 버튼을 한번 더 누르면 방향이 바뀐다.

* **로그창**

![로그창](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu13_ko.png)

컨버터를 작동시키고난뒤 또는 프로그램에 버그가 나서 작동이 중지될때 뜨는 창이다. 디버그가 활성화되어있지 않은 빌드는 이창이 뜨지 않고 그냥 중지가 되어버린다.

* **키입력창**

![키입럭창](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu15_ko.png)

단축키 변경 설정창에서 변경하려는 키를 더블클릭했을때 나오는 창으로, 원하는 키를 누르고 닫으면 적용된다. 그런데 `Ctrl+키` 를 입력했을때 키 부분이 네모로 뜨는 일은 정상적인 일이며 이는 프로세싱은 `Ctrl` 과 동시에 눌린 키를 일반 키와 다르게 인식해서 그런깃이다.

* **스킨빌더창**

![스킨빌더창](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu16_ko.png)

각 이미지 위치에 파일을 드래그앤 드롭 해넣으면 적용된다. 미리보기창은 완벽하지는 않지만 대충 어떤 모습일지 짐작할 수 있으며 버튼을 마우스로 눌러볼 수 있다.
스킨빌더를 사용하기 위해서는 android.jar이 필요하다. 경로는 최상위 겅로/External 에 놓는것이 기본이며 이 경로는 Path.xml에서 변경할 수 있다.(현재는 상대경로만 가능해서 sdk를 설치했더라도 android.jar을 빼내어 복사해주어야 한다.)

* **프로젝트 관리창**

현재 버전(v2.0.0-4b)에는 오류때문에 비활성화되어있다. 개발이 완료되면 추가하겠다.
유니터에서 사용하는 언클라우드 서비스를 적용해 팩을 업로드/다운로드할수 있는 기능이다.


## 기본 단축키

키를 눌렀을때 텍스트 에디터에 적히는 단축키들은 모두 텍스트를 편집중에 작동하지 않는다.<br>
*Shift+number shortcut from 1.4 is removed.*

* `SelectAll (Ctrl+A)` : 모두 선택
* `Copy (Ctrl+C)` : 복사
* `Cut (Ctrl+X)` : 자르기
* `Paste (Ctrl+V)` : 붙이기
* `Undo (Ctrl+Z)` : 되돌리기(led에디터)
* `Redo (Ctrl+Y)` : 다시하기(led에디터)
* `RegisterQ (Ctrl+Q)` : 선택한 텍스트를 `PrintQ` 빠른 입력 텍스트로 지정한다.
* `RegisterR (Ctrl+E)` : 선택한 텍스트를 `PrintE` 빠른 입력 텍스트로 지정한다.
* `Save (Ctrl+S)` : 저장(덮어쓰기)
* `Export keyLED (Ctrl+Shift+S)` : led의 유니패드 비호환 문법을 전부 제거하여 저장한다. 새로운 파일에 저장된다.
* `Export keySound (Ctrl+Shift+S)` : 키사운드 내용을 가지고 유니팩을 만든다. 사용되는 모든 Led는 유니패드 비호환 문법이 제거되고 파일명이 적용된 버튼에 맞게 바뀌며, 사용되는 모든 음원파일은 `sounds` 폴더로 복사된다.
* `TransportL (Shift+.)` : 프레임 슬라이더를 1프레임만큼 왼쪽으로 이동시킨다.
* `TransportR (Shift+,)(Tab)` : 프레임 슬라이더를 1프레임만큼 오른쪽으로 이동시킨다.
* `Play (Space)(Ctrl+Space)` : led를 재생한다.
* `Rewind (R)` : led를 처음부터 재생한다.
* `Stop(P)` : 프레임 슬라이더를 마지막으로 조작한 위치로 이동시킨다.
* `Loop (L)(Ctrl+L)` : led 반복재생을 끄거나 킨다.
* `OpenFind (Ctrl+F)` : 찾기바꾸기 창을 열었다 닫는다.
* `ResetFocus (Ctrl+T)` : 지금 조작중인 ui 요소가 포커스를 잃게 만든다. 텍스트 에디터 편집중에 이 키를 눌러서 마우스로 다른곳을 클릭하지 않고 텍스트 편집중에 사용할수 없는 단축키들을 사용할수 있게 된다.
* `PrintQ (Q)` : `PrintQ` 빠른 입력의 내용을 텍스트 에디터에 출력한다.
* `PrintE (E)` : `PrintE` 빠른 입력의 내용을 텍스트 에디터에 출력한다.
* `StartFromCursor (Ctrl+1)` : 커서 위치에서 시작 옵션을 끄고 킨다.
* `AutoStop (Ctrl+2)` : 자동 정지 옵션을 끄고 킨다.
* `AutoInputUp (W)` : 색상 선택 커서를 위로 이동시킨다. default input에서만 사용할수 있다.
* `AutoInputDown (S)` : 색상 선택 커서를 아래로 이동시킨다.
* `AutoInputLeft (A)` : 색상 선택 커서를 왼쪽으로 이동시킨다.
* `AutoInputRight (D)` : 색상 선택 커서를 오른쪽으로 이동시킨다.
* `KeySoundClear (Ctrl+P)` : 키사운드 창에서 재생하고있는 음원들과 led를 모두 멈춘다.

## 그 외

* **고정 출력 단축키를 추가하는 방법**

좌출2.0에서는 `PrintQ` 와 `PrintE` 처럼 변화하는 빠른 입력도 지정할수 있지만 고정된 빠른 입력 키도 지정할수 있다. 예를들면 좌출1.4에서 `o`
 를 누르면 `on` 이 다음줄에 출력되는것과 같은 것인데, 이런 고정출력 키는 여러개도 만들수 있다.<br>
좌출에는 `Shortcuts.xml` 이라는 설정파일이 있다. 여기의 하단의 `external` 태그로 되어있는 항목이 그것들이다. 원하는 고정출력을 만들려면, 그중 하나를 복사해서 붙인다음, id를 겹치지 않게 증가시킨다. 설정할수 있는 옵션들은 다음과 같다.
 
  * `태그의 내용물` : 고정출력 키의 이름(겹치면 동일한 기능으로 인식한다.)
  * `textEditor` : 이 키가 텍스트를 편집중에도 반응할지를 결정하며, `true` (텍스트 편집중에만), `false` (편집중이 아닐때만), `neutral` (두경우 모두)을 값으로 적을수 있다.
  * `mode` : 이 키가 어떤 입력 모드에서만 반응할지를 결정하며, `AutoInput` (default input), `ManualInput` (1.x input), `CyxMode` 를 값으로 적을수 있으며, `|` 을 사이에 두고 여러개 적을수도 있다.
  * `text` : 키를 입력했을때 출력할 내용이다. 줄바꿈은 `\n` , 역슬래시는 `\\` 으로 입력해야한다.
`ctrl` , `shift` 와 같은 옵션은 직접 설정하기보다는 단축키 수정창에서 수정하는것을 추천한다.

사실 `internal` 단축키도 id만 겹치지 않고 연속적이게 하면 하나의 기능에 단축키를 여러개 할당할수 있다.

* **설정 저장과 관련해서**

v2.0.0 프로덕션 이후 버전을 설치하는 경우에는 업데이트시 설정파일이 삭제되지 않는다. 그런데 프로그램 제거를 할때는 삭제된다. 설정파일을 저장하고싶으면 `설치경로/PositionWriter_[bit]/data` 폴더내의 `Settings.xml` , `Colors.xml` , `Shortcuts.xml` , `Path.xml` 이 그것들이고 이것을 잘라서 새로 설치한곳의 `data` 폴더 내에 붙여넣으면 복원될것이다.

* **Midi.xml**

나중에 추가하겠다. 현재는 미디 지원이 그저 마우스로패드를 누르는것을 대체하는 수준이고 미디번호도 연속적이지 않으면 사용할 수 없다. External.pde에 가면 midi.xml의 계수들이 어떻게 사용되는지 알 수 있다.
~~그니까 말하고 튀기인가<<~~

* **한글 번역**

`설치경로/PositionWeiter_[bit]/data/fonts` 내에는 두가지 폰트가 있다. Source code pro와 정고딕이 그것들인데, ui 텍스트를 표시하는데 사용되는 Source code pro는 한글이 네모로 표시된다. 한글 폰트를 준비해서 같은 파일 이름으로 바꿔서 채워넣으면 된다.
그리고 `Default.xml` 의 `title` , `text` , `hint` , `description` 파라미터들을 바꿔주면 된다.<br>
현재 버전에서 오류메시지는 한글화할수 없다.

* **led에디터에서 마우스를 누를때 출력이 되게끔 만드는 방법**

최상위 폴더에 `jeonjehong` 이라는 이름을 가진 파일을 만들면 된다.

* **좌출의 파일 구조**

좌출에는 `Path.xml` 이라는 설정파일이 있다. 이 파일에는 led와 키사운드 파일들의 기본 저장 위치가 저장되어있는데, `GlobalPath` 는 최상위 폴더이며 나머지는 모두 그 폴더의 하위 폴더로 생성된다. 현재는 상대경로만 사용할 수 있다.<br>
```
>최상위 폴더
ㅏ-->/Led_saved : led 기본 저장폴더
ㅣ  ㄴ-->led 파일
ㅏ-->/KeySound_saved : 키사운드 기본 저장폴더
ㅣ  ㄴ-->/키사운드 폴더
ㅣ     ㅏ-->info : 일반적인 유니팩의 info와 같다.
ㅣ     ㅏ-->keySound : 음원들의 위치를 저장한다.(절대경로)
ㅣ     ㅏ-->keyLED : led파일들의 위치를 저장한다.(절대경로)
ㅣ     ㄴ-->.project : 프로젝트의 다른 정보를 저장한다.(현재버전에는 제목만 저장한다)
ㅏ-->/Projects : 유니팩들을 저장하는 폴더
ㅣ  ㄴ-->/유니팩 제목
ㅣ     ㅏ-->info
ㅣ     ㅏ-->keySound
ㅣ     ㅏ-->/sounds
ㅣ     ㅏ-->/keyLED
ㅏ..>/Autosaved : 자동저장된 led들이 저장되는 곳
ㅏ..>/External : 추가 파일들을 저장하는 곳
```

* **키가 안먹힐때**

가끔씩 `Ctrl` 키가 떼어지는 이벤트를 잡지 못하여 `Ctrl` 을 뗐는데도 키가 안먹히는 경우가 있다. 이경우엔 `Ctrl` 키를 눌렀다 떼면 된다.

* **텍스트에디터에 뷁이 안쳐져요!**

정고딕 폰트에 없는 문자는 표시가 안된다. 좋은 폰트가 있으면 추천 바란다. 단, 무료로 사용이 가능해야한다. ~~그리고 당연히 어울려야하며<< 용량도 작아야한다.~~

## 끝

사용법은 이게 전부이지만, 직접 유니팩 만드는 과정을 시연해보는 동영상도 준비해볼 생각이다.