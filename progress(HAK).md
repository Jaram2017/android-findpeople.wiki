 스터디 진행 -정성학  
# [progress]  

# [앱의 구조가 보여서 개발 방향이 보이는 정도의 공부가 목표.]  

# 목차  
1. [공부진행순서](https://github.com/Jaram2017/android-findpeople/wiki/progress(HAK)#%EA%B3%B5%EB%B6%80-%EC%A7%84%ED%96%89-%EC%88%9C%EC%84%9C)  
2. [17-09-04](https://github.com/Jaram2017/android-findpeople/wiki/progress(HAK)#0904)  
3. [17-09-06](https://github.com/Jaram2017/android-findpeople/wiki/progress(HAK)#0906)  
4. [17-09-12](https://github.com/Jaram2017/android-findpeople/wiki/progress(HAK)#0912)  
5. [17-09-15](https://github.com/Jaram2017/android-findpeople/wiki/progress(HAK)#0915)  
6. [17-09-19](https://github.com/Jaram2017/android-findpeople/wiki/progress(HAK)#0919)  
7. [17-09-21](https://github.com/Jaram2017/android-findpeople/wiki/progress(HAK)#0921)  
8. [17-09-25](https://github.com/Jaram2017/android-findpeople/wiki/progress(HAK)#0925)  
9. [17-09-28](https://github.com/Jaram2017/android-findpeople/wiki/progress(HAK)#0928)  
10. [17-09-29](https://github.com/Jaram2017/android-findpeople/wiki/progress(HAK)#0929)  
11. [17-10-16](https://github.com/Jaram2017/android-findpeople/wiki/progress(HAK)#1016)  
12. [17-11-05](https://github.com/Jaram2017/android-findpeople/wiki/progress(HAK)#1105)  
  
## 공부 진행 순서  
[xml]  
1. linear layout  
2. relative layout  
3. grid layout  
4. table layout(지금은 쓰이지 않는다.)  
5. list layout  
6. button  
7. spinner  
8. drawer layout, drawer  

tool bar(최신) = action bar  

[java]  
1. activity  
button click listen  
2. list view(어렵), grid view 자바와 함께, 다른 layout을 함께 공부.  
3. life-cycle(생명주기)  
4. fragment  
  
마무리. 개발스타일 or React공부  
  
  
  
# [09/04]  
### linear layout공부
< linear layout >  
[orientation]  
![](https://github.com/jshagold/Android-2017summer-/blob/feature/hak/image_hak/linearlayout%20vertical.PNG?raw=true)   
linear layout을 가로(horizontal)로 표현할지 세로(vertical)로 표현할지 선택해준다.(default값은 horizontal이다)  
ex) android:orientation="vertical"
  
  
[padding, margin]  
padding은 view와 내용사이의 공간이고 margin은 layout과 view사이의 공간이다.(default값은 둘다 0이다)  
![](https://github.com/jshagold/Android-2017summer-/blob/feature/hak/image_hak/padding,%20margin.PNG?raw=true)  
ex) android:padding="30dp"   android:layout_margin="30dp"  
  
[layout_weight]  
weight는 가중치이다. weight는 화면에서 얼마나 많은 공간을 차지해야 하는지에 대한 값을 할당한다.(default는 0이다)    
하나의 가중치가 1이고 나머지가 0이면 가중치가 1인것이 화면을 전부 차지한다.  
* 소수점 단위 사용 가능. (예. 1.2)   
* 특정 단위가 아닌 전체에 대한 비율의 개념으로 사용.   
* 지정하지 않았을 때의 기본 값은 0. (내용만큼의 크기 차지.)   
* 가중치가 적용되는 방향(width 또는 height)의 값이 "0dp"이어야 함.  
layout_weight 속성을 사용할 때 주의할 점은 orientation 속성에 의해 결정된 방향에 따라, layout_width 또는 layout_height 속성 값이 "0dp"로 설정되어야 정확히 의도하는 결과가 표시된다는 것입니다.  
ex) android:layout_weight="1.0"  
![](https://github.com/jshagold/Android-2017summer-/blob/feature/hak/image_hak/weightSum.PNG?raw=true)  
레이아웃 전체의 weight합을 정함으로써 할당되지 않은 만큼 공백이 만들어진다.  
  
  
출처: http://recipes4dev.tistory.com/89, https://developer.android.com

# [09/06]  
### linear layout 나머지 공부, relative layout시작  
< layout 공통 >   
* 길이 조정  
ex) android:layout_width="12dp"  
* 높이 조정  
ex) android:layout_height="33dp"    
* 배경 색 조정  
ex) android:background="#00d15e"  
* 텍스트 크기 조정  
ex) android:textSize="30dp"  
  
[wrap_content]  
자신의 내용물만큼만 표시.  
ex) android:layout_width="wrap_content"  
  
[match_parent]  
match_parent는 Layout 또는 View 위젯을 상위 Layout또는 parent view에 맞추어 크기조정  
ex) android:layout_width="match_parent"  
![](https://github.com/jshagold/Android-2017summer-/blob/feature/hak/image_hak/layout%EA%B3%B5%ED%86%B5.PNG?raw=true)  
  
  
[layout_gravity]
layout 안에서의 위치 선정  
ex) android:layout_gravity="center"  
![](https://github.com/jshagold/Android-2017summer-/blob/feature/hak/image_hak/layout_gravity%EA%B0%92.PNG?raw=true)  
  
[gravity]  
view 안에서의 위치선정
ex) android:gravity="bottom"
![](https://github.com/jshagold/Android-2017summer-/blob/feature/hak/image_hak/gravity%EC%98%88%EC%8B%9C.PNG?raw=true)  
  
  
  
  
  
- linear layout -  
[measureWithLargestChild]  
가장 큰 넓이의 child view크기로 통일(수평배치일땐 길이조정, 수직배치일땐 높이조정)  
ex) android:measureWithLargestChild="true" true면 활성화 false면 비활성화  
  
[baselineAligend]  
글자가 들어있는 뷰중에서 가장 크기가 큰 뷰를 기준으로 정렬(수평배치인 경우에만 적용된다. default는 true)  
ex) android:baselineAligned="true" true면 활성화 false면 비활성화   
baselineAligned를 쓰는이유  
![](https://github.com/jshagold/Android-2017summer-/blob/feature/hak/image_hak/baselineAligned%EC%98%88%EC%8B%9C.PNG?raw=true)  
baselineAligned="false"로 하면 잘 맞춰진다.  
출처: http://aroundck.tistory.com/2576  
  
  
[baselineAlignedChildIndex]  
ex) android:baselineAlignedChildIndex="0"  
하위 메뉴의 위젯 중 몇번째 위젯에 정렬을 맞출 지 결정. 0은 첫번째, 1은 2번째..  
  
출처: http://pdongpdong.tistory.com/29 [피동피동]  



# [09/12]  
< layout공통 >  
"View는 유저에게 보여지는 하나의 화면 단위"라고 생각 할 수 있다.  
그러므로 view를 상속 받으면 유저들이 볼 수 있다고 생각하면 된다.  
  
  
- 안드로이드에서 사용되는 단위 -  
px: 픽셀
in: 인치
mm: 밀리미터
pt: 포인트
dp(dip): 밀도에 따른 크기   
sp(sip): 폰트의 가변적 크기  
  
미리 정의된 속성 값  
* match_parent: 부모의 주어진 크기를 전부 채운다.
* warp_content: 내부에 있는 view만큼 크기를 맞춘다.
    
패딩(android:padding): view와 view안에 포함된 view의 간격 설정. 안쪽여백  
마진(android:layout_margin): 부모view와 자신과의 간격 설정. 바깥여백  
  
<View에서 사용되는 속성들>
xml에서 id값 설정  
ex) android:id="@+id/my_btn"  
* @: xml 구문분석기가 문자열을 분석해서 해당 문자열이 ID리소스로써 사용되어야 한다는 것을 지시하는것  
* +: (R.java파일에)새로운 리소스 이름을 추가해야 한다는것을 의미한다.(id문자열에 '+'가 없는경우는 기존에 선언된 id값을 사용하겠다는 의미이다. ex) android:id="@id/test" =>먼저 test라는 id가 미리 선언 되어야 하며 선언된 id중 test를 사용하겠다는 뜻이다.)  
  
  
  
- Relative_Layout -  
<Relative layout의 상속 계층도>  
 java.lang.Object  
  -android.view.View  
   -android.view.ViewGroup  
    -android.widget.RelativeLayout  
  
배치 관련 속성을 지정하지 않은 view위젯을 추가하면 그 view위젯은 RelativeLayout의 왼쪽위에 표시된다.  
배치 관련 속성을 지정하지 않은 위젯을 하나 더 추가하면 나중에 추가된 view위젯이 먼저 추가됐던 view위젯 위에 오버랩되어 표시된다.  
  
![](https://github.com/Jaram2017/Android_findpeople/blob/SungHak/image_hak/Relativelayout.PNG?raw=true)  
![](https://github.com/Jaram2017/Android_findpeople/blob/SungHak/image_hak/Relativelayout2.PNG?raw=true)  
  
* Relative Layout의 속성  
![](https://github.com/Jaram2017/Android_findpeople/blob/SungHak/image_hak/Relativelayout3.PNG?raw=true)  



# [09/15]  
- git -  
commit message에 "closes #(issue number)"(ex- "closes #12")를 치면 커밋한 브랜치가 master브랜치로 합쳐질때 이슈도 닫힌다.  
repository에 한번에 올릴수있는 파일하나의 용량은 100MB다.  
  
  
- Relative layout -  
< Alignment(맞춤정렬) >  
Alignment속성  
![](https://github.com/Jaram2017/Android_findpeople/blob/SungHak/image_hak/relative%20alignment%EC%86%8D%EC%84%B1.PNG?raw=true)  
  
>문제점  
기준 view 아래에 위치하면서(layout_below) alignBottom을 하면 view가 보이지 않는다.(issues #1)  

<start, end>  
시스템 언어설정이 한국어라면 start=left, end=right와 동일하다. 한국어가 기본적으로 LTR(left to right), 왼쪽에서 오른쪽으로 읽고 쓰는 구조라서 컨텐츠의 start가 left이고 end가 right이다. 하지만 RTL(right to left)언어를 쓰는 나라는 start와 end가 반대이다. 그러므로 일반적인 상황에서는 left, right보다는 star, end를 써야 좋다.  
  
# [09/19]  
wunderlist앱 초기화면 같은 레이아웃을 만들어 봤습니다. 18~19일  
[아이콘화면](https://github.com/Jaram2017/Android_findpeople/blob/SungHak/image_hak/homework_img/20170919_result/Screenshot_2017-09-19-20-23-23.png?raw=true)
[첫화면](https://github.com/Jaram2017/Android_findpeople/blob/SungHak/image_hak/homework_img/20170919_result/Screenshot_2017-09-19-20-24-47.png?raw=true)  
[메뉴버튼화면](https://github.com/Jaram2017/Android_findpeople/blob/SungHak/image_hak/homework_img/20170919_result/Screenshot_2017-09-19-20-24-50.png?raw=true)  

[뼈대]  
안드로이드 스튜디오에서 프로젝트를 만들 때 선택할 수 있는 'Navigation Drawer Activity'를 사용했고 기본 화면은 LinearLayout을 사용했다.  
  
[화면구성]  
툴바, float버튼은 'Navigation Drawer Activity'로 설정하면 기본적으로 구성된다.  
layout은 button view로만 구성했고 weightSum을 10으로 했고 각 view는 weight를 1로했다.  
gravity를 적용해서 button안의 text위치를 조정했다.   
  
* 모든 view에 대해 width, height는 필수요소이다.  
* weight를 쓸때는 layout이 wrap_content가 아닌 match_parent를 써야한다. ex) 1평짜리공간에 tv소파침대책상등을 놓으라고하는꼴  
  
* layout안에 layout을 넣을수 있다.  
> Linearlayout
> 
>     Linearlayout
>     /Linearlayout
>
>     Linearlayout
>     /Linearlayout
> 
> /Linearlayout  
  
# [09/21]  
  
19일에 만든 linearlayout으로 만들었던 화면을 relativelayout으로 똑같게 만들어 봤다. 20~21  
  
[화면구성]  
![](https://raw.githubusercontent.com/Jaram2017/android-findpeople/7950142ed417b822e30a8cb01e300446e4961b0b/image_hak/homework_img/20170921_result/%EC%BA%A1%EC%B2%98.PNG)  
아래 button부분만 linearlayout이고 나머지 레이아웃들은 모두 relativelayout이다.  
  
레이아웃 사이사이에 공백이 생기지 않게 하려고 우선 부모 레이아웃에 맞췄다.  
> android:layout_alignParentleft="true"  
> android:layout_alignParentRight="true"   
  
그다음 한 레이아웃을 기준으로 잡고 나머지 레이아웃을 기준으로 잡은 레이아웃 옆에 위치한다는 속성을 넣으면 크기가 자동으로 맞춰진다.  
> android:layout_toRightOf="@id/기준레이아웃id"  
  
레이아웃을 맞춘 후에 하위 view크기를 match_parent로 하면 레이아웃 크기에 맞춰서 크기가 조절된다.  
  
  
# [09/25]  
- TableLayout -  
[기본형태]
tablelayout은 기본적으로 <TableRow>를 지정해서 행을 만들고 tablerow안에 view를 추가해서 열을 만든다.  
ex)
<TableLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <TableRow>
        <TextView
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:text="AAAAAAAAA"/>
        <TextView
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:text="BBB"/>
    </TableRow>
    <TableRow>
        <TextView
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:text="111"/>
    </TableRow>
</TableLayout>  

tablelayout의 column의 개수는 가장 많은 cell을 가진 tablerow의 cell개수에 맞춰진다.  
모자란 cell 개수는 빈 공간으로 남겨진다.  

[stretchColumns]
android:stretchColumns="1,3"  
=> tablelayout에 표기. 두번째, 세번째열을 남는 공간을 모두 차지하도록 늘려서(stretch)표시한다.(숫자는 0부터시작, 전체선택은*)  
  
[테두리]  
테두리효과는 배경에 색을 넣고 margin, padding을 주어서 테두리처럼 보이게 하는 수 밖에 없다. (거지같다)  
  
[지정한 열에 cell추가]  
android:layout_column="4"  
=> view에 표기. 5번째 열의 위치로 이동(예시)  
  
[특정한 열 감추기]  
android:collapseColumns="1,2"  
=> tablelayout에 표기. 숫자위치의 열을 감춘다. (stretch를 적용해도 빈공간이 생긴다.)  
  
[특정한 열 줄이기]  
android:shrinkColumns="숫자"  
=> tablelayout에 표기. 숫자위치의 열의 길이를 줄인다. content가 화면밖으로 나갈정도면 개행을 해서 줄인다는 뜻이다.(전체는 *)  
  
[cell너비조정]  
가중치를 사용하면 된다. view에 사용하면 view의 가로 길이를 조정. tablerow에 사용하면 row의 세로길이를 조정할수있다. 
  
[column이동하기]  
android:layout_column="숫자"  
=> view에 표기. 지정되어있지 않은 열(빈 공간)로 이동하는건 문제가있다.  
  
<< TableLayout은 GridLayout에 비해 쓰이지 않는다. >>  
  
# [09/28]  
- Grid Layout -  
[orientation]  
Linearlayout에서 쓸때와 같다.  
  
[weight]  
Linearlayout에서 쓸때와 같다.  
  
[columnCount, rowCount]  
android:columnCount="숫자", android:rowCount="숫자"  
=> gridlayout에 표기. 최대 열, 행의 개수 지정.  
orientation이 horizontal일 때는 columCount, vertical일 때는 rowCount만 적용된다.  
  
[cell좌표]  
android:layout_row="숫자" android:layout_column="숫자"  
=> 숫자입력은 행렬과 같다([0,1]이런식). 입력한 좌표에 이미 다른view가 있다면 그 view를 덮어씌워버린다.(좋지않음)
좌표가 겹치면 화면이 이상해진다;  
  
[layout_gravity]  
android:layout_gravity="속성" 속성(top,bottom,left,등등)  
=> 속성의 위치로 정렬을 해준다.  
* 속성에 fill을 쓰면남은 칸들을 전부 채운다.  
  
[rowSpan, columnSpan]  
android:layout_rowSpan="숫자", android:layout_columnSpan="숫자"  
=> 숫자만큼의 칸의 공간은 차지하지만 view의 크기를 조정해주지않으면 빈공간으로 보인다.  
![](https://github.com/Jaram2017/android-findpeople/blob/SungHak/image_hak/layout/Gridlayout/rowspan,columnspan.PNG?raw=true)  
![](https://github.com/Jaram2017/android-findpeople/blob/SungHak/image_hak/layout/Gridlayout/rowspan,columnspan2.PNG?raw=true)  
  
  
# [09/29]  
< scroll view >  
- scroll view는 한개의 뷰나 레이아웃만 포함할수있다.   
- scroll view가 스크롤을 하는거라 화면크기가 정해져 있지 않다. 그래서 하위view가 match_parent를 써도 인식을 못한다.   
  
[좌우스크롤]  
=> HorizontalScrollView를 사용해야한다.  
[상하스크롤]  
=> ScrollView를 사용해야한다.  
  
< 상하좌우스크롤을 사용하고싶으면 horizontalscrollview와 scrollview를 중첩해서 사용해야한다. >    
  
  
# [10/16]  
< 액티비티 여러개쓰기 >  
일단 MainActivity말고 다른Activity와 layout을 준비한다.  
그다음 AndroidManifest.xml에 새로만든 Activity를 등록한다.<필수!!>  
[AndroidManifest.xml]  
Activity를 등록하려면 이 파일에 <activity>태그를 추가해줘야한다.  
ex)
<activity
  android:name=".StartActivity"
  android:label="아 안한다니까">
    <intent-filter>
      <action android:name="android.intent.action.MAIN" />

      <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
  
  
[StartActivity]  
Intent로 어떤 동작을할지 먼저 선언.  
ex) Intent intent = new Intent(this, 작동할activity.class);  
  
그다음 startActivity함수에 적용.  
ex) startActivity(intent);  
  
  
# [11/05]  
< ExpandableListView >  
ExpandableListView를 사용하는 이유는 ListView안에 ListView를 넣고 싶을 때 사용한다.(ListView안에 ListView를 안만들어도 됨)  
ExpandalbeListView도 기본구성은 ListView와 같다.(Data -> ExpandableAdapter -> ExpandableListView)  
![](https://raw.githubusercontent.com/Jaram2017/android-findpeople/20126c5e17cda8bd0015c460f7dcbea8b066c2c0/image_hak/listview/adapter.PNG)  
  
 [xml]  
ExpandableListView의 android:groupindicator=""속성은  
![](https://github.com/Jaram2017/android-findpeople/blob/SungHak/image_hak/listview/groupindicator.PNG?raw=true)  
이미지의 위쪽화살표 부분(^ Android)을 정의하고 사용자가 바꿀수있다.  
ExpandbleListView는 xml파일이 두개 필요하다.(parent listview, child listview)  
  
 [adapter]  
BaseExpandableListAdapter를 상속해서 커스텀ExpandListViewAdapter를 구성한다.  
내가 작성한 코드는 HashMap을 이용해서 parent를 key로 주고 value를 child로 주었다.  
사용자가 정의할수있기 때문에 hashmap이 아니라 list로 주어도 상관없다.  
Child는 클래스를 새로만들어서 값을 저장했다.  
  
(상속받는 함수들)  
- getGroup(int groupPosition) = parentlist에서 groupPosition을 반환한다.  
- getGroupCount() = 그룹사이즈 반환  
- getGroupId(int groupPosition) = 그룹ID반환  
- getGroupView(int groupPosition, boolean isExpanded) = 그룹view 각각의 row(row에 대한 설정 가능)  
- getChild(int groupPosition, int childPosition) = childview반환  
주의할점은 childview를 반환할때(getChild함수) 그룹포지션과 차일드포지션을 무조건int로 받는다.  
- getChildrenCount(int groupPosition) = childview 사이즈 반환  
- getChildId(int groupPosition, int childPosition) = childview id반환  
- getChildView(int groupPosition, int childPosition, boolean isLastChild) = childview 각각의 row(row에 대한 설정 가능)  
  
  
간단한 예제코드라서 위의 이미지처럼 데이터를 따로 받아오는게 아니라 MainActivity에서 데이터값을 바로 넣어줬다.  
ex)  

        ArrayList<String> child = new ArrayList<String>();
        child.add(0, "first");
        child.add(1, "second");
        adapter.addTest("One", child, 0);

        ArrayList<String> child2 = new ArrayList<String>();
        child2.add(0, "dul");
        child2.add(1, "set");
        adapter.addTest("Two", child2, 1);

  
  
  
  
# [Top](https://github.com/Jaram2017/android-findpeople/wiki/progress(HAK)#progress)