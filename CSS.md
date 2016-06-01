## CSS에서 사용되는 태그 정리

CSS에서 사용 되는 태그들을 정리하였다. 기본적으로 CSS2 기반으로 설명하지만, CSS3 관련 태그는 따로 표시 하였다.

***

**`<style> 속성`**

* 끝부분에**' ; '**로 끝났음을 표시

div.box(div에서 class가 box인것)
div .box (box 클래스인 div)

* class 두개 줄때는 한칸띄고 입력,
* class 이름은 숫자와 특수문자를 사용하면 안된다.
* style 태그 안에서는 위에서부터 순차적으로 적용
* `*` 모든 태그들에 적용

dvi.*4
`<div class=""></div>` class 속성을 가진 div 태그 4개생성


**다중선택**

해당 태그. 항목에 같은 값이 필요하면 ,로 연결한다.

Ex)

html,body {height:100%;}
body {margin:0;}

***

**line**

Ex) 태그안에 직접 넣는 인라인 방식의 스타일링

`<div style="border:1px red solid; width:100px; height:100px;"></div>`

**1px 두께의 100px X 100px 크기의 빨간 테두리를 가진 사각형**

***

`<div style="border:1px red solid;>asdf</div>`

`<span style="border:1px red solid;>asdf</span>`

**차이점**

div - 글씨 크기에 상관없이 가로로 긴 사각형 (블록태그)
span - 글씨크게 맞춘 크기의 사각형 (인라인태그)

***

**Internal style sheet**

페이지내/특정 영역에 적용

Ex)

`<style>`

    span {border:1px red solid;}

    .box {border:1px red solid; width:100px; height:100px;}

 ` </style>`

**`*`class : 해당 영역을 특정하는 이름** : 스타일 시트내에서 적용 할때. 클래스네임을 사용하여 적용시킨다.

***

**CSS Syntax**

`h1 {color:blue; font=size:12px;}`

`선택 태그 {요소:값 ; 요소:값;}`

***

**Extrenal Style Sheet**

외부에 존재하는 스타일시트 파일을 적용시킴

**.css 파일을 만들어서 적용**

<link>태그로 불러온다.

`<link rel="stylesheet" href="external.css">`

한번에 여러개 생성

w100+h100+bg+ov

출력값

widht :100px;
height : 100px;
background:#000
overflow: hiddnen;

***

**boxmodel**

박스형태 영역에 관한 속성들

* **width** : 너비, block 속성의 태그 = 기본크기가 auto(나의 부모만큼의 크기),

    * min-width(작아지는 최소값, 수치이상 넘어가면 자동으로 커짐)
    * max-width(커지는 최대값, 수치이상 넘어가면 자동으로 여백이 생김)

* **height** : 높이 auto(컨텐츠의 크기만큼의 크기)
 
    * min-height(컨텐츠가 없어도 해당 수치만큼 표시, 늘어나면 자동으로 늘어남)
    * max-height(컨텐츠 만큼 표시하다가 설정된 수치 이상 늘어나면 컨텐츠가 초과함)

* **padding** : 안쪽 여백
* **border** : 외곽선
* **margin** : 바깥 여백, 위치잡는 용도가 아님

**boxmodel 총 크기는 여백까지 포함한 모든 값**

Ex)
가로 너비 w 100 + pad 10*2 + border 1*2 + margin 20*2 = 162px

**body는 기본적으로 8px씩 가짐**

**부모를 결정하는 법** : 브라우저 > html > body > 태그들

**%값과 auto의 차이**
* % : 해당 %를 유지하면서 늘어남, 예를 들어 padding을 줄경우 '100% + padding값' 만큼 증가
* auto : 부모 값에 맞춰서 비율이 늘거나 줄어듬, 예를 들어 padding을 줄경우 '(부모의 길이 - padding값)에서 남는 부분'으로 변경

***

**border**

외곽선과 관련된 태그

* border-top, left, right, bottom : 해당 부분만 표시

        * -width :선 두께
        * -color : 색
        * -style:선 스타일
* top, right, bottom, left : 1개 전체 적용, 2-3 : 안 적힌 부분은 대각선 위치에 적용

Ex) 1px 5px 3px

화면에 표시되는 출력 값 : Top 1px right 5px bottom 3px left  5px

Ex2)
  border-width:1px 2px 3px 4px;
  border-color:red green blue orange;
  border-style:solid dotted dashed double;

화면에 표시되는 출력 값 :  TOP = 1px red solid, RIGHT = 2px green dotted, BOTTOM = 3px blue dashed, LEFT = 4px orange double

**CSS3 border**

라운드가 들어간 사각형 OR 원만들기

라운드 써클

border-radius: 10px 20px 30px 40px;

해당 부분의 값 만큼 라운드가 들어간다.

50% = 원형

***
**margin**

바깥 쪽 여백을 넣거나 줄이는 요소

* margin : 0 auto; - 가운데 정렬로 보이게됨. border 처럼 대각선으로 적용, width값 기준으로 마진 값을 적용하기 때문에 가운데 정렬과는 다르다. (width값이 존재해야한다.)

* margin- top, right, bottom, left : 해당 부분에 마진을 준다

* margin 기본적으로 margin값이 상하로 겹쳐지면 겹치지만 한쪽의 특정값이 크면 그 값을 따라가고, 겹친다.

참고 항목 : https://opentutorials.org/course/45/62

***
**padding**

안 쪽 여백을 넣거나 줄이는 요소

* 0 auto; 존재하지 않음

* padding:; 기본적인 안쪽 여백 주기 
* padding-top: ; 상단에 여백주기
* padding-right: ; 우측에 여백주기
* padding-bottom: ; 하단에 여백주기
* padding-left: ; 좌측에 여백주기

***
**background**

배경에 색이나 이미지와 관련된 요소

**height 값이 배경을 보여주는 공간이므로, 이 값이 제대로 존재해야 페이지에 정상적으로 표시가 된다.**

* background-image : 기본적으로 반복으로 출력.
* background-color : 색추가
* background-positon : 위치설정(이미지만가능)

     * top center left right bottom, x,y축의 값, %값 이 들어감(음수, 상대값도 가능)

     * background-position: center bottom 20px;
       = bottom에서 20px 떨어진곳에서 중간에 위치

* background-repeat : 반복설정, 기본적으로 반복해서 적용이 되기 때문에 따로 설정이 필요하다.
     
     * no-repeat 반복 x
     * repeat-x : 가로로 반복
     * repeat-y : 세로로 반복

**CSS3 background**

* background-size
     
     * cover : 가장 짧은 값에 포지션위치에 맞춰서 이미지를 배치
     * contain : 가장 간 값에 포지션위치에 맞춰서 이미지를 배치

* background-attachment : 백그라운드 고정

     * fixed : 스크롤시에도 이미지가 고정
     * local : 내용과 함께 일정 영역 스크롤
     * inline 태그로 해당 항목에 적용된 효과를 다르게하거나, 크기를 변경 할 수 있다.

***

**overflow**

컨텐츠의 내용이 설정한 영역값을 초과 할 경우, 이를 보여주거나 숨기는 기능

* hidden : 컨텐츠의 크기가 주어진 크기값(W,H값)이상이면 숨긴다.
* visible : 기본 디폴트 상태, 컨텐츠의 크기가 주어진 크기값(W,H값) 이상이라도 보여줌

W : 부모만큼의 값, H : 컨텐츠만큼의 값, height 값은 입력해 놓는게 좋음

***
**float**

해당 속성이 들어간 태그를 Float상태로 만들어서 컨텐츠를 겹쳐 놓는 방법

* float은 공중에 떠있다.
* 위에 있는 엘리먼트에 영향을 주지 않기 때문에 순서를 잘 넣어야한다.
* 컨텐츠가 float를 피해감
* float 속한 위치를 잘 파악해야한다.

left, right : 해당 방향으로 정렬

[레이아웃 만들기 예시1](https://github.com/YIRer/project/blob/master/style_sheet/float4.html)
[레이아웃 만들기 예시2](https://github.com/YIRer/project/tree/master/style_sheet/layout.html)

***

**outline 아웃라인**
outline: 1px red solid;

선택한 항목의 외곽선을 보여주는 기능이다. 따라서 border와는 다르게 크기나 margin, padding 등에 영향을 주지 않음 

***

margin:0 auto; 가운데 정렬

***

**clear 클리어**

float와 관련있는 속성,

clear:left,right,both 속성 부여가 가능

left,right = 좌,우 값중 가장 높이 값이 큰 요소를 기준으로 배열
both = 두 값중에 가장 긴 요소를 기준으로 배열. 시작지점이 해당 요소가 기준이 아니다. 공간을 주려면 마진을 요소에 줄 것.

***
*list-style:none; 리스트 앞에 붙은 것들을 안보이게함

***
**display 웹 페이지 상에서 태그가 표현되는 형식을 설정**







**말줄임기능 적용**
overflow:hidden; white-space:nowrap; text-overflow:ellipsis;
hidden 한 부분에 말줄임표 

**캐스케이딩**

아이디 선택 : #
클래스 : .

https://opentutorials.org/course/45/7

아이디> 클래스> 태그 순으로 적용

태그를 합칠 경우 클래스 대신 적용 가능

아이디 태그는 모든 경우에서도 최상위 순위로 적용

But, Body(부모..?)스타알이 가장 최우선적으로 적용됨

태그안에 !important를 넣으면 어떤 경우에도 최우선으로 적용함

***
`*` 모든 태그를 선택, 성능저하 유발

원하는 태그에 스타일을 줄 경우, 따로 잡아서 수정해야함.

**css2**

자식 선택자

띄어쓰기로 구분

> : 조건이 있는 경우 하위안에 모든 경우를 선택

`ul>li` : ul안에 모든 li에 적용
`ul>li p` : ul안에 있는 li중 모든 p 태그에 적용

***
**next 선택자**

+ : 앞에서 선택한 선택자 다음을 선택함

Ex) .menu+li

`div.*3>div. =`

`<div class=""><div class=""><div><div>`

`<div class=""><div class=""><div><div>`

`<div class=""><div class=""><div><div>`

`,` : 동시 선택
`~` : .menu~li : 해당 요소를 제외한 모든 요소를 선택

***
**속성 선택자**

`a[title="갑"]{border:1px red solid;}` : a 태그중에 title 속성 값이 "갑"인 태그에 border값을 적용

class="color-model"

[class^="color-"] : class 중 color-로 시작하는 모든 속성

[class$="model"] : class 중 model로 끝나는 모든 속성

[class*="text"] : class 중 text가 포함되는 모슨 속성 선택
