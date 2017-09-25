>> this is translation of korean document. Under construction.

# How to use this software
> *Some people do not use program because there is no manual. I don't want that!*


This is simple explanation of PositionWritrr 2.0. This document has 3 steps. They are UI, shortcuts, and other things.

## UI
PositionWriter has 3 frames. They are led editor, keySound editor, settings and they can found on right of window.

### KeyLED

At first, there is nothing in led editor, you can load led file with dragging file from file explorer. Saving action overwrites loaded file. But if no file loaded(or no file exists in save psth), new file will created.
Defsult save path is GlobalPath (Documents/PositionWriter)/Led_saved.

![led editor](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu1_en.png)

사용자는 패드 버튼을 클릭해서 led 명령을 입력할수 있다.
패드 버튼을 한번 누를 경우에는 몇 가지 방식으로 동작한다.
이때 사용자는 3가지 모드중 하나를 선택할수 있다.(한개는 autoaplay이므로 제외.)
모드는 설정창에서 변경할수 있다.
각 모드에 대해 동작은 다음과 같다.
* `default input` (autoinput)
  1. 기본 행동 : `on [y] [x] [색]` 을 입력한다.
  2. 한 프레임 내에 같은 좌표에 `on` 이 있을 경우 : 그 `on` 을 삭제한다.
  3. 같은 좌표가 먼저 켜져 있었을 경우 : `off` 를 입력한다.
  4. 한 프레임 내에 같은 좌표에 `off` 가 있을 경우 : 만약 입력하려는 색상이 `off` 이전의 것과 같은 경우, `off` 가 삭제된다. 아니라면
 `off` 가 삭제되고 `on` 이 입력된다.
* `1.x input` (manualinput, 수동입력 모드) - 1.4버전의 기본 입력방식이다.
  * 패드를 누르면 좌표가 찍힌다.
  * 프린트 단축키로 미리 설정해져있는 `on` , `off` , `delay` 를 입력할수 있다.
* `right off mode`
  * 마우스 왼쪽버튼으로 `on` 명령어 입력
  * 마우스 오른쪽버튼으로 `off` 명령어 입력

이와 같이 복잡한 동작을 넣은 이유는 `on` 과 `off` 를 같은 버튼으로 조작할수 있게 하면서 생각하지 못했던 중복을 없애기 위해서이다.
현재 버전에는 이 상황에 따른 동작을 비활성화하는 옵션이 없지만 업데이트를 하면서 넣을 생각이다.

여기서 색은 벨로시티 색과 html 색을 사용할 수 있는데, 현재 버전에서는 두개를 동시에 자동입력으로 입력할 수 없다. 두개를 모두 사용하려면 직접 입력하거나 나중에 일괄 바꾸기를 할 수 있다.

벨로시티 선택창과 html색상 선택창은 다음과 같다.

![vel창](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu2_ko.png)![html창](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu3_ko.png)

html색상을 선택하면 벨로시티 선택창의 선택 기호가 없어지는 것을 볼 수 있다.

하지만 저런 몇가지 동작으로 모든 것을 할수는 없다. 특히 딜레이 명령은 시간을 직접 입력해야하다보니 저렇게 자동입력을 만들수가 없었다.
그래서 텍스트 에디터가 있다.

![텍스트 에디터](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu4_ko.png)

줄바꿈은 `\n` ,역슬래시는 `\\` 으로 적어야 한다.
그리고 계산식 사용이 활성화되어있을 경우, `[` 와 `]` 도 `\[` 와 `\]` 로 적어주어야 한다.

계산식은 `[]` 으로 숫자를 캡쳐할수 있는 기능인데, 찾기 칸의 `[]` 안에는 논리값이, 바꾸기 칸의 `[]` 안에는 정수값이 들어가야한다.
연산자는 `+` `-` `*` `/` `%` (정수->정수) `>` `<` `>=` `<=` (정수->논리) `&&` `||` (논리->논리) `==` (정수->정수나 논리->논리)<br>
그리고 괄호, `?:` (삼항 연산자, `논리?정수:정수` 처럼 사용한다.) 를 사용할수 있다.
연산자 우선순위는 c언어와 같다.<br>
찾기칸에는 각 `[]` 마다 다른 식별자를 사용함으로써 변수를 생성할수 있고, 이것을 바꾸기에 활용할수 있다. 
바꾸기에서는 `index` 와 `frame` 변수를 추가로 사용할수 있는데 이것은 각각 "몇번째로 일치하는 내용인지"와 "그 캡쳐영역이 있는 줄의 프레임 번호"를 의미하고 0부터 시작한다.<br>
예시로 `on [y>0] [x>0] auto [c>=0]` 을 `on [x] [y] auto [c]` 로 바꾸면 led가 y=x 방향(보이는거로는 y=-x)으로 뒤집힌다.

현재 버전에서는 계산식으로 헥사코드를 변경할 수 없지만 업데이트를 통해 헥사코드 지원도 추가할 예정이다.

그리고 텍스트 에디터는 거의 항상 패드버튼과 상태가 동기화 되어있지만 때로 패드버튼이 제대로 갱신이 안되는 경우가 있다. 이것은 오류이므로 개발자에게  상황을 포함한 오류제보를 해주기를 바라며 50줄 이상의 텍스트를 자르기 또는 붙이기 하는걸로 해결할수 있다.

다음으로는 프레임 컨트롤을 살펴보자.

![프레임 컨트롤](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu5_ko.png)

프레임 슬라이더 위치에 입력을 활성화하면 패드 버튼을 눌러서 입력하는 내용들이 프레임 슬라이더를 따라가게 된다. 총 프레임 개수가 3개여도 저게 활성화된 상태고 슬라이더가 첫번째 프레임에 가 있다면 패드버튼으로 입력한 명령은 첫번째 딜레이 앞으로 들어가게 된다.

프레임 슬라이더에서 루프는 마우스 우클릭으로 조작할수 있다. 한쪽 방향으로 드래그하면 루프가 설정되고, 드래그하는 방향을 바꿔서 처음 마우스를 누른 위치를 지나가서 떼면 루프가 해제된다.

마지막으로 입력한 위치의 위쪽 반은 커서위치에서시작, 아래 반은 자동정지가 활성화되었음을 의미한다.
커서 위치에서 시작은 재생버튼을 눌렀을때 커서가 있는 위치에서 시작할건가를 의미하고 자동정지는 led재생이 끝나면 바로 원상태로 되돌릴것인가를 의미한다. 자동정지가 활성화되어있지 않은 경우에는 `Stop (P)` 를 눌러 마지막으로 입력한 위치로 되돌아올수 있다. 
마지막으로 입력한 위치는 사용자가 직접 프레임슬라이더를 조작했을때 업데이트된다.

재생버튼은 일시정지 역할도 한다. 누를때마다 정지하는게 거슬린다면 위 버튼에는 없지만 r 키로 처음부터 재생할수 있다.

오른쪽의 빠른 입력 버튼은 누르는거 이외에도 `PrintQ (Q)` 와 `PrintE (E)` 로 입력할수 있다. 저 내용물은 텍스트 에디터에서 일부분을 선택하고 `RegisterQ (Ctrl+Q)` 와 `RegisterE (Ctrl+E)` 를 눌러서 등록할 수 있다.

밑의 상태바는 자동저장이나 저장 등의 이벤트와 오류 메시지가 출력되는데,

![상태바](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu6_ko.png)

오류메시지는 보통 첫번째 오류만 표시되지만 텍스트 에디터에서 커서가 다른 오류 위에 있으면 그 오류가 표시된다.

### KeySound

좌표출럭기는 원래 led 에디터기에 키사운드 지원은 led보다는 약하다. 하지만 유니팩을 만들기 위해서는 반드시 필요하기에 넣었다.
키사운드는 유니팩 폴더를 드래그앤드롭해서 불러올수 있다.

![키사운드창](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu7_ko.png)

밑의 사운드와 led리스트는 선택된 버튼과 동기화된다.

이상태에서 버튼에 사운드나 led를 추가하면 된다. 좌표출력기 내부의 파일뷰에서는 파일을 선택해서 하단의 리스트 또는 버튼으로 드래그하면 되는데 버튼으로 드래그할경우에는 선택된 파일이 음원인지 led인지를 내부에서 알아내어 맞는 장소에 추가된다.
파일탐색기에서 드래그앤드롭을 해오는 경우에는 순서를 알수 없이 리스트 하단에 추가된다. (이름순 정렬이 아니다!)<br>
<br>(이때 순서가 깨지는 이유를 모르니 해결이 불가능하다... ~~그냥 음원 한개씩 추가하자~~ )<br>

좌출 내부의 파일뷰에서는 음원파일은 더블클릭해 재생할수 있고 밑의 두 리스트의 항목도 더블클릭하면 재생해볼수 있다.
Led리스트의 항목을 마우스 오른쪽버튼로 더블클릭하면 led탭으로 이동되며 해당 led가 로딩된다. 이전에 작업하던 led가 저장되지 않으니 주의.
그리고 편집을 마치고 저장하면 키사운드탭으로 돌아가서 다시 로딩 버튼을 누르면 변경된 led를 적용할수 있다.

![사운드와 led가 추가된 상태](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu8_ko.png)

이때 패드버튼을 누르면 led와 사운드가 나오는데 재생하지 않고 선택만 하려면 마우스 우클릭으로 선택하면 된다.

체인버튼을 누르면 다중매핑 번호들이 초기화된다.

![loop번호](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu9_ko.png)

밑의 리스트들에서 파일을 선택하면 루프번호 편집이 가능하다. 0번은 버튼을 누른상태에서만 재생죈다.

### 설정창

![설정창](https://github.com/EX867/PositionWriter/blob/master/_image/pw2_htu/pw2_htu10_ko.png)

자동 로드를 활성화하면 좌출을 종료할때 열려있던 프로젝트가 다시 로딩된다.

입력모드는 위에서 설명한건 모두 기본 입력모드(자동입력모드)에 해당하는 내용이다. 1.x모드는 1.x모드 기본 입력모드인데 **2.0 시뮬레이션(?)에서는 `Shift+숫자` 단축키를 지원하지 않는다.**

mc키워드 무시 옵션은 유니터용 팩을 로딩했을때 mc는 잘못된 명령이라고 나오는 오류를 무시하게 해주는 옵션이다. 좌출은 체인 라이팅이 없기때문에 mc명령들은 무시된다.

버튼개수나 체인개수를 바꾼 후에는 적용버튼을 눌러야지만 적용된다.

미디장치 스캔 버튼은 아직 제대로 지원하는 기능이 아니다. `Midi.xml` 에서 설정 가능한 간단한 수식으로 런치패드와 같은 연속적인 미디 번호를 가진 장비를 입력장치로 사용할수 있지만 미디 출력은 되지 않는다.<br>
~~개발자가 런패가 없어서 안만들었다고 한다.~~

### 다른 창들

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

키를 눌렀을때 텍스트 에디터에 적히는 단축키들은 모두 텍스트를 편집중에 작동하지 않는다.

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