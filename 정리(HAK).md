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
> layout에 width와 height속성은 필수 요소이다.  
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
>1 LinearLayout  
>2    LinearLayout  
>3    /LinearLayout  
>4 /LinearLayout  
  
  
  
  
  
  
  