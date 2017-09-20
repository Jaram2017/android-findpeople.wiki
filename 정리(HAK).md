# 공부내용 정리  
  
# 공부할 내용  
  
  
  
## < layout 공통 >  
"View는 사용자에게 보여지는 하나의 화면 단위"라고 생각 할 수 있다.  
그러므로 view를 상속 받은 것은 사용자들이 눈으로 볼 수 있다고 생각하면 된다.  
  
  
  
### [안드로이드에서 사용되는 단위]  
> px: 픽셀  
> in: 인치  
> pt: 포인트  
> dp(dip): 밀도에 따른 크기  
> sp(sip): 폰트의 가변적 크기    
  
  
  
### [미리 정의된 속성 값]  
> width="": 가로 속성  
> height="": 세로 속성  
> **View에 width와 height속성은 필수 요소이다.**  
> match_parent: parent의 주어진 크기를 전부 채운다.  
> warp_content: 내부에 있는 view만큼 크기를 맞춘다.  
![](https://github.com/Jaram2017/Android_findpeople/blob/SungHak/image_hak/layout%EA%B3%B5%ED%86%B5.PNG?raw=true)  
  
### [마진과 패딩]  
padding: view 와 view안에 포함된 view의 간격 설정.(안쪽여백)  
margin: parent view와 자신과의 간격 설정.(바깥여백)  
  
  
  
### [View에서 사용되는 속성들]  
xml에서 id값 설정(ex- android:id="@+id/my_btn")  
> @: xml구문분석기가 문자열을 분석해서 해당 문자열이 ID resource로써 사용되어야 한다는 것을 지시하는것  
> +: (R.java파일에) 새로운 resource 이름을 추가해야 한다는 것을 의미한다  
> ex- android:id="id@/test" => 먼저 test라는 id가 미리 선언이 되어야 하면 선언된 id들 중에 test라는 id를 사용하겠다는 것이다.  
  
  
### [배경 색]  
> android:background="색상표"  
> 색상 표 예시 ex) #FF01A3  
  
  
### [텍스트]  
> android:text="텍스트입력"  
> android:textSize="크기입력" 크기 예시 => 30dp  
  
### [다중 레이아웃]  
한 화면 안에 여러개의 레이아웃을 쓰고 싶을 땐 레이아웃 안에 레이아웃을 지정하면 된다.  
예시)  

## < Linear Layout >  
### [orientation]  
linear layout을 가로(horizontal)로 표현할지 세로(vertical)로 표현할지 선택해준다.  
(default값은 horizontal이다.)  
ex)  
> android:orientation="vertical"  
> android:orientation="horizontal"  
  
### [weight(가중치)]  
'weight'는 가중치이고 화면에서 얼마나 많은 공간을 차지할지에 대한 값을 할당한다.    
> 한 개 view의 weight가 '1'이고 나머지 view의 가중치가 '0'이라면 weight가 '1'인 view가 화면을 전부 차지한다.  
* default값은 '0'
* 특정한 단위가 아닌 전체에 대한 비율의 개념으로 사용
* 소수점 단위 사용 가능(ex- layout_weight="0.5")  
* 가중치가 적용되는 방향(width, height)의 값이 '0dp'여야 함
 * orientation속성에 의해 결정된 방향에 따라 width나 height값이 '0dp'로 설정되어야 정확하게 의도하는 결과가 표시됨  
  
  
  
  