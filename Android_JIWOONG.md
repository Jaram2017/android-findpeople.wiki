# <앱 개발에 대해 어느정도 이해가 잡힌 수준으로 만들기> #

## 자바 기반으로 앱개발 학습 ##
## XML 기초적인 내용 학습 ##


자바 학습과정 위주 올릴 예정

앱 개발에 필요한 내용의 경우 별도의 표시를 첨부해서 올릴예정




## [09/17] ##  
이전에 학습했던
Java 클래스와 상속에 대해서 간단하게 정리하고 복습
![ClassStudying](https://i.imgur.com/GO5ZBYk.png)  



***

  
JavaFx로 간단하게 시스템 구현해보기  
![Javafx](https://i.imgur.com/ursXw5J.png)   
***  



## [09/26] ##



android:layout_width = ”  “

android:layout_height = ”  “

: 뷰의 폭과 높이를 설정해준다. 빈 칸 안에는 세 가지의 효과가 들어갈 수 있는데,

– wrap_content : 뷰 안에 들어있는 내용물의 크기에 맞게 뷰의 크기가 결정.

– match_parent : 부모 컨테이너의 남아있는 모든 여유 공간을 채움.

– fill_parent : 부모 컨테이너의 남아있는 모든 여유 공간을 채움.


| 단위     | 단위 표현        | 설명                                                                   |
|----------|------------------|------------------------------------------------------------------------|
| px       | 픽셀             | 화면 픽셀                                                              |
| dp / dip | 밀도 독립적 픽셀 | 160dip 화면을 기준으로 한 픽셀                                         |
| sp / sip | 축적 독립적 픽셀 | 가변 글꼴을 기준으로 한 픽셀로 dp와 유사하나 글꼴의 설정에 따라 달라짐 |
| in       | 인치             | 1인치로 된 물리적 길이                                                 |
| mm       | 밀리미터         | 1밀리미터로 된 물리적 길이                                             |
| em       | 텍스트 크기      | 글꼴과 상관없이 동일한 텍스트 크기 표시                                |



## [09/27] ##  
LinearLayout은 차일드뷰를 일렬로 배치하는 레이아웃으로  
XML문서에 나타나는 순서대로 뷰가 배치된다.  
구조 자체는 굉장히 단순하면서도 직관적이기에 사용 빈도가 매우 높다.  
LinearLayout의 가장 중요한 속성은 orientation이다.  
차일드를 일렬로 배치하는 방법은 수평, 수직 두가지가 있다.  
vertical은 차일드를 위에서 아래로 수직으로 배치, horizontal은 차일드를 왼쪽에서 오른쪽으로 수평으로 배치한다.  
orientation 속성을 지정하지 않은 LinearLayout의 default값은 vertical이다.  
  
다음은 RelativeLayout에 관하여 알아보았다.  
RelativeLayout은 위젯과 부모와의 위치관계 또는 위젯끼리의 관계를 지정함으로써 뷰를 배치하는 레이아웃이다.  
다음은 RelativeLayout의 주요 속성에 관한 글을 받아적었다.  
  

| 속성                                      | 설명                                                                            |
|-------------------------------------------|---------------------------------------------------------------------------------|
| layout_above                              | ~의 위에 배치한다.                                                              |
| layout_below                              | ~의 아래에 배치한다.                                                            |
| layout_toLeftOf                           | ~의 왼쪽에 배치한다.                                                            |
| layout_toRightOf                          | ~의 오른쪽에 배치한다.                                                          |
| layout_alignLeft                          | ~와 왼쪽 변을 맞춘다.                                                           |
| layout_alignTop                           | ~와 위쪽 변을 맞춘다.                                                           |
| layout_alignRight                         | ~와 오른쪽 변을 맞춘다                                                          |
| layout_alignBottom                        | ~와 아래쪽 변을 맞춘다.                                                         |
| layout_alignParentLeft                    | true이면 부모와 왼쪽 변을 맞춘다.                                               |
| layout_alignParentRight                   | true이면 부모와 위쪽 변을 맞춘다.                                               |
| layout_alignParentTop                     | true이면 부모와 위쪽 변을 맞춘다.                                               |
| layout_alignParentBottom                  | true이면 부모와 아래쪽 변을 맞춘다.                                             |
| layout_alignBaseline                      | ~와 베이스라인을 맞춘다.                                                        |
| layout_alignWithParentIfMissing           | layout_toLeftOf 등의 속성에 대해 앵커가 발견되지 않으면 부모를 앵커로 사용한다. |
| layout_centerHorizontal                   | true이면 부모의 수평 중앙에 배치한다.                                           |
| layout_centerVertical                     | true이면 부모의 수직 중앙에 배치한다.                                           |
| layout_centerInParent                     | true이면 부모의 수평, 수직 중앙에 배치한다.                                     |


## [09/28] ##  
LinearLayout에 관하여 좀 더 응용해서 알아보았다.  
baselineAlign 속성과 background(색상) 속성을 적용해보았다.  
![Vertical](https://i.imgur.com/izSiTNB.png)
  
background속성의 경우 색을 여러가지로 해보았고 상당히 다양한 색을 맞춰볼 수 있다는 것을 알 수 있었다.  
baselineAlign 속성의 경우에는 높이가 다른 차일드 뷰를 수평으로 나란히 배치할 때  
아래쪽 면을 가지런히 정렬할 것인가 아닌가를 지정한다.  
orientation이 vertical일 때는 확인하기가 어려웠고, horizontal로 할 때 속성이 두드러지게 보인다.  
***  
  
![False](https://i.imgur.com/UM9YsGm.png)  
baselineAlign 값을 false로 주었을 때의 모습이다.  
보시다시피 중구난방이다.  

  
![True](https://i.imgur.com/1ydJ2kE.png)  
baselineAlign 값을 true로 주었을 때의 모습이다.  
false일때와는 달리 좀 더 정돈된 모습을 보여준다.  

  
다음 주소는 내가 연습한 코드의 예시이다.  
[코드예시](https://github.com/Jaram2017/android-findpeople/commit/d0e1c5e04c06d219490e496cade69fd1bc807959) 
  
  
  
***  
## [09/29] ##  
  
RelativeLayout은 내부의 뷰를 중첩된 형태로 구성이 가능하며 부모뷰 또는 같은 자식뷰들의 영역에 대해 상대적인 위치를 지정할 수 있다.
예를 들면 부모뷰를 기준으로 가운데 정렬을 하거나 하단/상단, 오른쪽/왼쪽으로 정렬 할 수 있다. 또한 자식뷰를 기준으로 왼쪽,오른쪽,상단,하단으로 정렬 할 수 있다.  
  
  
Relative Layout에 관하여 간단하게 연습을 해보았다.  
[코드예시](https://github.com/Jaram2017/android-findpeople/commit/8d2872b9635faebed8bfa2cbe4fde2f440d22f72)  
부모뷰를 기준으로 정렬하는 예제이다. 부모뷰인 RelativeLayout은 화면에 꽉 차도록 크기가 지정되었으며, 5개의 버튼은 각각의 정렬될 속성의 값을 주어 정렬 시켰다.  
  
![Imgur](https://i.imgur.com/WFVsrTq.png)  
  
  
  
이름을 한글로 놓으니 맥북의 안드로이드 스튜디오에서는 표시가 되지 않았다.  
다음부터 맥북 안드로이드 스튜디오에서 텍스트 네임을 넣을 때는 영어로 넣어야겠다.  
  
  
  
![Imgur](https://i.imgur.com/K1N3FLg.png)
위의 코드 예시에서 이름을 영어로 바꾼 내용이다.  
  


## [11/06] ##
Linearlayout에 관한 내용을 부실하게 공부한 것 같아서
복습삼아서 다시 한번 공부하였다.

Linearlayout를 중첩해서 만들어보자.

<LinearLayout>
  
 <LinearLayout>
  
 </LinearLayout>
  
 <LinearLayout>
  
 </LinearLayout>
  
</LinearLayout>
글자가 보이지 않아서 사진으로 대체함
  
![Imgur](https://i.imgur.com/apDRplD.png)
  
  
이런식으로 구성하면 간단하게 중첩 리니어 레이아웃 구성이 가능하다.
  
일단 나와있는 예제를 풀고자 하였지만
글 작성에 오류가 있는지 리니어레이아웃 한쪽은 보이지가 않는다.
다시 한번 체크해봐야될것 같다.
  
![Imgur](https://i.imgur.com/xWnamHh.png)
  
  
다음 내용으로 정리해놓은 것은 배경 색이다.
    
![Imgur](https://i.imgur.com/QkPmWRv.png)
![Imgur](https://i.imgur.com/BsGV9tL.png)
![Imgur](https://i.imgur.com/B1QXVNV.png)
![Imgur](https://i.imgur.com/jZpKqsm.png)


## [11/20] ##
  
** Grid Layout에 대하여 간단하게 공부  
  
![공부파트](https://i.imgur.com/KExfFUy.png)  
공부할 내용을 표기한 사진이다.  
  
![Imgur](https://i.imgur.com/bUwOxlY.png)  
Grid : 격자무늬란 뜻으로, Grid Layout이라 함은 격자 모양의 표에 차일드를 배치한다.  
  
셀의 위치와 크기를 다양하게 변형할 수 있고, 셀끼리 병합도 가능해서 응용 가능성이 많다.  
  
| 속성                 | 설명                                                                                                           |
|----------------------|----------------------------------------------------------------------------------------------------------------|
| orientation          | 배치의 방향. 디폴트는 가로 우선인 horizontal                                                                   |
| columnCount          | 최대 열 개수 지정. 한 행이 이 개수를 초과하면 아래 행으로 자동 개행                                            |
| rowCount             | 최대 행 개수 지정. 한 행이 이 개수를 초과하면 오른쪽 열로 자동 개행                                            |
| alignmentMode        | 차일드 정렬의 기준을 지정.  alignBounds(차일드 외곽 기준), alignMargins(마진을 기준). 디폴트 값은 alignMargins |
| columnOrderPreserved | 열의 경계를 인덱스의 오름차순으로 배치                                                                         |
| rowOrderPreserved    | 행의 경계를 인덱스의 오름차순으로 배치                                                                         |
| useDefaultMargins    | 차일드 뷰의 레이아웃에 별다른 지정이 없으면 차일드의 속성을 참조하여 계산한 디폴트 마진을 사용                 |
  
  
LayoutParams(레이아웃 파라미터)의 주요 속성은 다음과 같다.  
  
| 속성              | 설명                                                                                          |
|-------------------|-----------------------------------------------------------------------------------------------|
| layout_column     | 차일드가 배치될 셀의 열 좌표를 지정. 디폴트는 UNDEFINED 이며 차일드 순서에 따라 자동으로 계산 |
| layout_row        | 차일드가 배치될 셀의 행 좌표를 지정. 디폴트는 UNDEFINED 이며 차일드 순서에 따라 자동으로 계산 |
| layout_columnSpan | 차일드가 차지할 열 수를 지정. 디폴트는 1                                                      |
| layout_rowSpan    | 차일드가 차지할 행 수를 지정. 디폴트는 1                                                      |
| laouy_gravity     | 열 내에서의 차일드 정렬 방식을 지정. 디폴트는 LEFT | BASELINE                                 |
  
  
  
***
3행3열의 GridLayout을 간단하게 만들어보았다.
![Test1](https://i.imgur.com/0wHWrsB.png)  
[코드예시](https://github.com/Jaram2017/android-findpeople/blob/Jiwoong/GridLayoutTest.xml)  
  
## [셀의 좌표]  
그리드 레이아웃은 방향에 따라 셀을 연속적으로 배치하지만,
임의로 셀 좌표에 배치할 수 있다.  
  
  
### 3번 셀의 좌표를 (1,0)으로 배정해보았다. 
![Imgur](https://i.imgur.com/FzTiSDw.png)  
그림에서 처럼 강제로 이동한 후 그 이후에 다음 셀이 연속으로 배치된다.  
  
### 3번 셀의 좌표를 (1,1)으로 배정해보았다.
![Imgur](https://i.imgur.com/LvUV7Zv.png)  
그림에서와 같이 가운데로 이동한 후 그 이후에 다음 셀이 연속으로 배치된다.
[코드예시](https://github.com/Jaram2017/android-findpeople/blob/Jiwoong/GridLayoutTest2.xml)