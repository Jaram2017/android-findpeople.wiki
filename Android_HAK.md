# [Android_findpeople](https://github.com/Jaram2017/Android_findpeople)로 repository이동.  
  
  
  
  
스터디 진행 -정성학  
# [progress]  

# [앱의 구조가 보여서 개발 방향이 보이는 정도의 공부가 목표.]  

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



