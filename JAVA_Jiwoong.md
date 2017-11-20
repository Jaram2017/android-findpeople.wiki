안드로이드 내용과는 연관성이 떨어지는 자바 내용을 서술하겠습니다.


## [09/30] ##
금일 학습한 내용은 자바 문법 클래스에 대해서 다시 한번 복습하였다.
  
### 객체란?
객체(Object)란 물리적으로 존재하거나 추상적으로 생각할 수 있는 것 중에서 자신의 속성을 가지고 있고 다른 것과 식별 가능한 것을 말한다.  
객체는 속성과 동작으로 구성되어 있다.  
자바는 이 속성과 동작들을 각각 필드(field)와 메소드(method)라고 부른다.  

## 객체 지향 프로그래밍의 특징에 대해서 알아보자.  
### 캡슐화(Encapsulation)
캡슐화란 객체의 필드, 메소드를 하나로 묶고, 실제 구현 내용을 감추는 것을 말한다. 외부 객체는 객체 내부의 구조를 알지 못하며  
객체가 노출해서 제공하는 필드와 메소드만 이용할 수 있다.  
필드와 메소드를 캡슐화하여 보호하는 이유는 외부의 잘못된 사용으로 인해 객체가 손상되지 않도록 하는데 있다.  
자바 언어는 캡슐화된 멤버를 노출시킬 것인지, 숨길 것인지를 결정하기 위해 접근 제한자(Access Modifier)를 사용한다.  
접근 제한자는 객체의 필드와 메소드의 사용 범위를 제한함으로써 외부로부터 보호한다.  
  
### 상속(Inheritance)
일반적으로 상속은 부모가 가지고 있는 재산을 자식에게 물려주는 것을 말한다.  
객체 지향 프로그래밍에서도 부모 역할의 상위 객체와 자식 역할의 하위 객체가 있다. 상위 객체는 자기가 가지고 있는 필드와 메소드를 하위 객체에게 물려주어 하위 객체가 사용할 수 있도록 해준다. 상속은 상위 객체를 재사용해서 하위 객체를 쉽고 빨리 설계할 수 있도록 도와주고, 이미 잘 개발된 객체를 재사용해서 새로운 객체를 만들기 때문에 반복된 코드의 중복을 줄여준다. 상속은 상위 개체의 수정으로 모든 하위 객체들의 수정 효과를 가져오므로 유지 보수 시간을 최소화시켜주기도 한다.  

### 다형성(Polymorphism)
다형성은 같은 타입이지만 실행 결과가 다양한 객체를 이용할 수 있는 성질을 말한다. 코드 측면에서 보면 다형성은 하나의 타입에 여러 객체를 대입함으로써 다양한 기능을 이용할 수 있도록 해준다. 자바는 다형성을 위해 부모 클래스 또는 인터페이스의 타입 변환을 허용한다. 부모 타입에는 모든 자식 객체가 대입될 수 있고, 인터페이스 타입에는 모든 구현 객체가 대입될 수 있다. 다형성의 효과로 객체는 부품화가 가능하다. 예를 들어 자동차를 설계할 때 타이어 인터페이스 타입을 적용했다면 이 인터페이스를 구현할 실제 타이어들은 어떤 것이든 상관없이 장착(대입)이 가능하다.  
  
***  
## 클래스에 대해서 알아보자.
메모리에서 사용하고 싶은 객체가 있다면 우선 설계도로 해당 객체를 만드는 작업이 필요하다. 자바에서는 설계도가 바로 클래스(class)이다. 클래스에는 객체를 생성하기 위한 필드와 메소드가 정의되어 있다. 클래스로부터 만들어진 객체를 해당 클래스의 인스턴스(instance)라고 한다. 자동차 객체는 자동차 클래스의 인스턴스인 셈이다. 그리고 클래스로부터 객체를 만드는 과정을 인스턴스화라고 한다. 하나의 클래스로부터 여러 개의 인스턴스를 만들 수 있는데, 이것은 동일한 설계도로부터 여러 대의 자동차를 만드는 것과 동일하다.  
  
자바 언어는 영어 대소문자를 다른 문자로 취급하기 때문에 클래스 이름도 영어 대소문자를 구분한다. 관례적으로 클래스 이름이 단일 단어라면 첫 자를 대문자로 하고 나머지는 소문자로 작성한다. 만약 서로 다른 단어가 혼합된 이름을 사용한다면 각 단어의 첫 머리 글자는 대문자로 작성하는 것이 관례이다.  
```{.java}
Calculator, Car, Member, ChatClient, ChatServer, Web_Browser
```  
클래스 이름을 정했다면 "클래스이름.java"로 소스 파일을 생성해야 한다. 소스 파일 이름 역시 대소문자를 구분하므로 반드시 클래스 이름과 대소문자가 같도록 해야한다. 소스 파일을 열고 다음과 같이 클래스를 선언해준다.
  
```{.java}
public class 클래스이름 {

}
```    
여기서 public class 키워드는 클래스를 선언할 때 사용하며 반드시 소문자로 작성해야 한다. 클래스 이름 뒤에는 반드시 중괄호 {}를 붙여주는데, 중괄호 시작 { 은 클래스 선언의 시작을 알려주고 중괄호 끝 } 은 선언의 끝을 알려준다.  
  
#### [Student.java] 클래스 선언  
```{.java}
public class Student{
}
```  
#### [StudentExample.java] 클래스로 부터 객체 생성  
```{.java}
public class StudentExample {
    public static void main(String[] args){
        Student s1 = new Student();
        System.out.println("s1 변수가 Student 객체를 참조합니다.");
  
        Student s2 = new Student();
        System.out.println("s2 변수가 또 다른 Student 객체를 참조합니다.");
    }
}
```
 
***
## [10/01]
추가적으로 Class에 대해서 공부한 내용을 서술한다.    
## 생성자
생성자(Constructor)는 new 연산자와 같이 사용되어 클래스로부터 객체를 생성할 때 호출되어 객체의 초기화를 담당한다.  
객체 초기화란 필드를 초기화하거나, 메소드를 호출해서 객체를 사용할 준비를 하는 것을 말한다. 생성자를 실행시키지 않고는 클래스로부터 객체를 만들 수 없다. new 연산자에 의해 생성자가 성공적으로 실행되면 힙(heap) 영역에 객체가 생성되고 객체의 주소가 리턴된다. 리턴된 객체의 주소는 클래스 타입 변수에 저장되어 객체에 접근할 때 이용된다. 만약 생성자가 성공적으로 실행되지 않고 예외(에러)가 발생했다면 객체는 생성되지 않는다.  

### 생성자 오버로딩(Overloading)
외부에서 제공되는 다양한 데이터들을 이용해서 객체를 초기화하려면 생성자도 다양화될 필요가 있다. 예를 들어 Car 객체를 생성할 때 외부에서 제공되는 데이터가 없다면 기본 생성자로 Car 객체를 생성해야 하고, 외부에서 model 데이터가 제공되거나 model과 color가 제공될 경우에도 Car 객체를 생성할 수 있어야 한다. 생성자가 하나뿐이라면 이러한 요구 조건을 수용할 수 없다. 그래서 자바는 다양한 방법으로 객체를 생성할 수 있도록 생성자(Overloading)을 제공한다. 생성자 오버로딩이란 매개 변수를 달리하는 생성자를 여러 개 선언하는 것을 말한다.  
  
  
#### [Car.java] 생성자의 오버로딩 
```{.java}
public class Car {
	//필드 
	String company = "벤츠자동차";
	String model;
	String color;
	int maxSpeed;
	
	//생성자
	Car(){
	}
	
	Car(String model){
		this.model = model;
	}
	
	Car(String model, String color){
		this.model = model;
		this.color = color;
	}
	
	Car(String model, String color, int maxSpeed){
		this.model = model;
		this.color = color;
		this.maxSpeed = maxSpeed;
	}
}
```  
  
#### [CarExample.java] 객체 생성 시 생성자 선택
```{.java}
public class CarExample {
	public static void main(String[] args) {
		Car car1 = new Car();
		System.out.println("car1.company : " + car1.company);
		System.out.println();
		
		Car car2 = new Car("자가용");
		System.out.println("car2.company : " + car2.company);
		System.out.println("car2.model : " + car2.model);
		System.out.println();
		
		Car car3 = new Car("자가용","빨강");
		System.out.println("car3.company : " + car3.company);
		System.out.println("car3.model : " + car3.model);
		System.out.println("car3.color : " + car3.color);
		System.out.println();
		
		Car car4 = new Car("자가용","검정", 300);
		System.out.println("car4.company : " + car4.company);
		System.out.println("car4.model : " + car4.model);
		System.out.println("car4.color : " + car4.color);
		System.out.println("car4.maxSpeed : " + car4.maxSpeed);
		System.out.println();
		
	}
}

```  
  
  
### Getter와 Setter 메소드
일반적으로 객체 지향 프로그래밍에서 객체의 데이터는 객체 외부에서 직접적으로 접근하는 것을 막는다. 그 이유는 객체의 데이터를 외부에서 마음대로 읽고 변경할 경우 객체의 무결성(결점이 없는 성질)이 깨어질 수 있기 때문이다.  
이러한 문제점을 해결하기 위해 객체 지향 프로그래밍에서는 메소드를 통해서 데이터를 변경하는 방법을 선호한다. 데이터는 외부에서 접근할 수 없도록 막고 메소드는 공개해서 외부에서 메소드를 통해 데이터를 접근하도록 유도한다. 그 이유는 메소드는 매개값을 검증해서 유효한 값만 데이터로 저장할 수 있기 때문이다. 이러한 역할을 하는 메소드가 Setter이다.  
예를 들어 자동차의 속도를 setSpeed() 메소드로 변경할 경우 다음과 같이 검증 코드를 작성할 수 있다.
```{.java}
void setSpeed(double speed) {
	if(speed < 0) {
		this.setSpeed = 0;
		return;
	} else {
		this.speed = speed;
	}
}
```  
외부에서 객체의 데이터를 읽을 때도 메소드를 사용하는 것이 좋다. 객체 외부에서 객체의 필드값을 사용하기에 부적절한 경우도 있다. 이런 경우에는 메소드로 필드값을 가공한 후 외부로 전달하면 된다. 이런 메소드가 바로 Getter이다. 예를 들어 자동차의 속도를 마일에서 KM 단위로 환산해서 외부로 리턴해주는 getSpeed()메소드를 다음과 같이 작성할 수 있다.
  
```{.java}
double getSpeed() {
	double km = speed*1.6;
	return km;
}
```  
***
## [10/04]
금일 배운 내용은 주로 예외처리에 관한 기본적인 내용과 기법이다.  
배운 내용을 서술하도록 한다. 
  
## 예외와 예외 클래스
컴퓨터 하드웨어의 오동작 또는 고장으로 인해 응용프로그램 실행 오류가 발생하는 것을 자바에서는 에러(error)라고 한다. 에러는 JVM 실행에 문제가 생겼다는 것이므로 JVM 위에서 실행되는 프로그램을 아무리 견고하게 만들어도 결국 실행 불능이 된다. 개발자는 이런 에러에 대처할 방법이 전혀 없다. 자바에서는 에러 이외에 예외(exception)라고 부르는 오류가 있다. 예외란 사용자의 잘못된 조작 또는 개발자의 잘못된 코딩으로 인해 발생하는 프로그램 오류를 말한다. 예외가 발생되면 프로그램은 곧바로 종료도니다는 점에서는 에러와 동일하다. 그러나 예외는 예외 처리(Exception Handling)를 통해 프로그램을 종료하지 않고 정상 실행 상태가 유지되도록 할 수 있다.  
  
예외는 두 가지 종류가 있다. 하나는 일반 예외(Exception)이고, 다른 하나는 실행 예외(Runtime Exception)이다. 일반 예외는 컴파일러 체크 예외라고도 하는데, 자바 소스를 컴파일하는 과정에서 예외 처리 코드가 필요한지 검사하기 때문이다. 만약 예외 처리 코드가 없다면 컴파일 오류가 발생한다. 실행 예외는 컴파일하는 과정에서 예외 처리 코드를 검사하지 않는 예외를 말한다. 컴파일 시 예외 처리를 확인하는 차이일 뿐, 두가지 예외는 모두 예외 처리가 필요하다. 자바에서는 예외를 클래스로 관리한다. JVM은 프로그램을 실행하는 도중에 예외가 발생하면 해당 예외 클래스로 객체를 생성한다. 그리고 나서 예외 처리 코드에서 예외 객체를 이용할 수 있도록 해준다. 모든 예외 클래스들은 다음과 같이 java.lang.Exception 클래스를 상속받는다. 
  
### 실행 예외  
실행 예외는 자바 컴파일러가 체크를 하지 않기 때문에 오로지 개발자의 경험에 의해서 예외 처리 코드를 삽입해야 한다. 만약 개발자가 실행 예외에 대해 예외 처리 코드를 넣지 않았을 경우, 해당 예외가 발생하면 프로그램은 곧바로 종료된다. 

#### NullPointerException
자바 프로그램에서 가장 빈번하게 발생하는 실행 예외는 java.lang.NullPointerException일 것이다. 이것은 객체 참조가 없는 상태, 즉 null 값을 갖는 참조 변수로 객체 접근 연산자인 도트(.)를 사용했을 때 발생한다. 객체가 없는 상태에서 객체를 사용하려 했으니 예외가 발생하는 것이다.  

#### [NullpointerExceptionExample.java] NullPointerException이 발생하는 경우
```{.java}
public class NullPointerExceptionExample {
	public static void main(String[] args) {
		String data = null;
		System.out.println(data.toString());
	}
}
```  
  
***
#### ArrayIndexOutOfBoundsException
배열에서 인덱스 범위를 초과하여 사용할 경우 실행 예외인 java.lang.ArrayIndexOutOFBoundsException이 발생한다. 예를 들어 길이가 3인 int[] arr = new int[3] 배열을 선언했다면, 배열 항목을 지정하기 위해 arr[0]~arr[2]를 사용할 수 있다. 하지만 arr[3]을 사용하면 인덱스 범위를 초과했기 때문에 ArrayIndexOutOfBoundsException이 발생한다.
```{.java}
public class ArrayIndexOutOfBoundnsException {
	public static void main(String[] args) {
		String data1 = args[0];
		String data2 = args[1];
		
		System.out.println("args[0]: " + data1);
		System.out.println("args[1]: " + data2);
	}
}
``` 
위 예제를 실행하면 3라인에서 ArrayIndexOutOfBoundsException이 발생한다. 그 이유는 두 개의 실행 매개값을 주지 않았기 때문에 args[0], args[1]과 같이 인덱스를 사용할 수 없다.  
  
***
#### NumberFormatException
프로그램을 개발하다 보면 문자열로 되어 있는 데이터를 숫자로 변경하는 경우가 자주 발생한다. 문자열을 숫자로 변환하는 방법은 여러 가지가 있지만 가장 많이 사용되는 코드는 다음과 같다.
  
| 반환 타입 | 메소드명(매개 변수)          | 설명                                 |
|-----------|------------------------------|--------------------------------------|
| int       | Integer.parseInt(String s)   | 주어진 문자열을 정수로 변환해서 리턴 |
| double    | Double.parseDouble(String s) | 주어진 문자열을 실수로 변환해서 리턴 |
  
Integer와 Double은 포장(Wrapper) 클래스라고 하는데, 11장에서 자세히 설명된다. 이 클래스의 정적 메소드인 parseXXX() 메소드를 이용하면 문자열을 숫자로 변환할 수 있다. 이 메소드들은 매개값인 문자열이 숫자로 변환될 수 있다면 숫자를 리턴하지만, 숫자로 변환될 수 없는 문자가 포함되어 있다면 java.lang.NumberFormatException을 발생시킨다.
#### [NumberFormatExceptionExample.java] NumberFormatException이 발생하는 경우
```{.java}
public class NumberFormatExceptionExample {
	public static void main(String[] args) {
		String data1 = "100";
		String data2 = "a100";
		
		int value1 = Integer.parseInt(data1);
		int value2 = Integer.parseInt(data2);
		
		int result = value1 + value2;
		System.out.println(data1 + "+" + data2 + "=" + result);
	}
}
``` 
data1 변수의 "100" 문자열은 숫자로 변환이 가능하기 때문에 6라인이 정상적으로 실행되지만, data2 변수의 "a100" 문자열은 숫자로 변환할 수 없기 때문에 다음과 같이 NumberFormatException이 발생한다.  
  
***
#### ClassCastException
타입 변환(Casting)은 상위 클래스와 하위 클래스 간에 발생하고 구현 클래스와 인터페이스 간에도 발생한다. 이러한 관계가 아니라면 클래스는 다른 클래스로 타입 변환할 수 없다. 억지로 타입 변환을 시도할 경우 ClassCastException이 발생한다.  
```{.java}
public class ClassCastExceptionExample {
	public static void main(String[] args) {
		Dog dog = new Dog();
		changeDog(dog);

		Cat cat = new Cat();
		changeDog(cat);
	}
	
	public static void changeDog(Animal animal) {
		Dog dog = (Dog) animal;
	}
}


class Animal {}
class Dog extends Animal {}
class Cat extends Animal {}
``` 
예제를 실행하면 12라인에서 ClassCastException이 발생한다. 그 이유는 7라인에서 Cat 객체를 매개값으로 주었기 때문에 Dog 타입으로 변환할 수 없다.  
  
  
***
## [11/19] ##  
  
## 자바 패키지
### 패키지(Package)
* 서로 관련된 클래스와 인터페이스를 컴파일한 클래스 파일들을 묶어 놓은 디렉터리  
* 하나의 응용 프로그램은 한 개 이상의 패키지로 작성  
* 패키지는 jar 파일로 압축할 수 있음  
  * JDK에서 제공하는 표준 패키지는 rt.jar에 압축

### 클래스 경로명
* 패키지 이름과 클래스 이름으로 완성  
![패키지1](https://i.imgur.com/ahZISc4.png)  
  
예시  
```{.java}
public class GoodCalc extends Calculator{
	public int add(int a, int b) {
		return a+b;
	}
	public int subtract(int a, int b) {
		return a-b;
	}
	public double average(int[] a) {
		double sum = 0;
		for(int i=0; i < a.length; i++)
			sum += a[i];
		return sum/a.length;
	}
	
	public static void main(String[] args) {
		Calculator c = new GoodCalc();
		System.out.println(c.add(2, 3));
		System.out.println(c.subtract(2, 3));
		System.out.println(c.average(new int[] {2,3,4}));
	}
	
	
}


abstract class Calculator{
	public abstract int add(int a, int b);
	public abstract int subtract(int a, int b);
	public abstract double average(int[] a);
}
```  
  
*** 
## [11/20] ##
  
### JDK의 주요 패키지
* java.lang  
  * 스트링, 수학 함수, 입출력 등 자바 프로그래밍에 필요한 기본적인 클래스와 인터페이스   
  * 자동으로 import 됨 - import 문 필요 없음  
  
* java.util  
  * 날짜, 시간, 벡터, 해시맵 등과 같은 다양한 유틸리티 클래스와 인터페이스 제공  
  
* java.io  
  * 키보드, 모니터, 프린터, 디스크 등에 입출력을 할 수 있는 클래스와 인터페이스 제공    
  
* java.awt  
  * GUI 프로그램을 작성하기 위한 AWT 패키지   
  
* java.swing
  * GUI 프로그래밍을 작성하기 위한 스윙 패키지  
  
### Object 클래스
* 모든 자바 클래스는 반드시 Object를 상속받도록 자동 컴파일  
  * 모든 클래스의 수퍼 클래스  
  * 모든 클래스가 상속받는 공통 메소드 포함  
  
| 메소드                     | 설명                                                        |
|----------------------------|-------------------------------------------------------------|
| boolean equals(Object obj) | obj가 가리키는 객체와 현재 객체를 비교하여 같으면 true 리턴 |
| Class getClass()           | 현 객체의 런타임 클래스를 리턴                              |
| int hashCode()             | 현 객체에 대한 해시 코드 값 리턴                            |
| String toString()          | 현 객체에 대한 문자열 표현을 리턴                           |
| void notify()              | 현 객체에 대해 대기하고 있는 하나의 스레드를 깨운다.        |
| void notifyAll()           | 현 객체에 대해 대기하고 있는 모든 스레드를 깨운다.          |
| void wait()                | 다른 스레드가 깨울 때까지 현재 스레드를 대기하게 한다.      |
  
  
* Object 클래스로 객체 속성 알아내기 (예시)  
```{.java}
class Point {
	int x, y;
	public Point(int x, int y) {
		this.x = x; this.y = y;
	}
}

public class ObjectPropertyEx {
	public static void main(String[] args) {
		Point p = new Point(2, 3);
		System.out.println(p.getClass().getName()); // 클래스 이름
		System.out.println(p.hashCode()); // 해시 코드 값 
		System.out.println(p.toString()); // 객체의 문자열 
	}
}
```  