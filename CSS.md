## CSS에서 사용되는 태그 정리

CSS에서 사용 되는 태그들을 정리하였다. 기본적으로 CSS2 기반으로 설명하지만, CSS3 관련 태그는 따로 표시 하였다.

***

**`<style> 속성`**

* 끝부분에**' ; '**로 끝났음을 표시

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





