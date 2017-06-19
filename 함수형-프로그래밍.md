# 함수형 프로그래밍

## 함수형 프로그래밍이란?

- 자료처리를 __수학적 함수__의 계산으로 취급하고 상태와 가변 데이터를 멀리하는 프로그래밍 패러다임
- 알론조 처리차 1930년대 개발한 __람다 대수__는 함수에 대한 이론적 기반을 세움
- 프로그래밍 언어가 아니라 수학적 추상화였지만, 함수형 프로그래밍의 근간을 이룸

---

## 대표적 프로그래밍 패러다임
### 명령형 프로그래밍
- 우리가 흔히 사용하는 언어 (C, C++, Java, ...)
- __상태를 바꾸는 것__을 강조
~~~
a = a + 1 (a의 상태를 바꿈)
~~~

### 함수형 프로그래밍 
- 클로저, 얼랭, 하스켈, 스칼라, F# 등
- __함수의 응용__을 강조 
~~~
a = a + 1 (불가능)
~~~

### 명령형 VS 함수형
- 명령형 프로그램은 프로그램의 상태 값을 바꿀 수 있는 __부작용__이 생길 수 있다.
- 따라서 같은 코드라도 실행되는 프로그램의 상태에 따라 다른 결과값을 낸다.
~~~
var toggleFlag = false;
function toggle(){
	toggleFlag = !toggleFlag;
}
~~~
- 반대로 함수형 코드에서는 함수의 출력값은 그 함수에 입력된 인수에만 의존
- 인수 x에 같은 값을 넣고 함수f를 호출하면 항상 f(x)라는 결과가 나옴.
~~~
function toggle(toggleFlag){
	return !toggleFlag;
}
~~~

---

## Why Functional Programming?

### 상태 라는 녀석은..
- 동작이 항상 일정하지 않고, __이때는 이랬다가 저때는 저랬다가__ 하는 현상을 만들어낸다.
- 상태를 추적하기 어렵다. 고로 __디버깅__하기 어렵다.
- 상태에 대한 의존성 때문에 __병렬화__하기 쉽지 않다.
- __멀티코어를 사용해서 얻을 수 있는 성능상의 이점__을 기대하기 어렵다.

> 스레드 간 레이스컨디션을 막기 위해 lock / atomic 걸어서 성능이 저하됐었다..


### 함수형 프로그래밍은 무상태(Stateless)를 지향한다.
- 어떤 동작이나 평가 값이 시시각각 변하지 않고 __언제나 일관적__이라는 뜻이다.
- 이랬다가 저랬다가 하는 동작을 만들어내지 않는다.
- 상태가 없는 __순수 함수__를 조합하여 큰 단위의 함수를 만드는 방식으로 프로그래밍을 한다.
- 코드의 재사용성과 조합성이 좋다.
- 상태에 의존하지 않기 때문에 병렬화 하기도 쉽다.
- 상태없는 순수 함수는 Java같은 언어에서의 정적 메서드와 같다.

> 스레드 제어를 위한 lock을 걸지 않아서 성능상 이점이 있다...


---

## 함수형 프로그래밍의 개념

### 순수 함수 (Pure Function)
- 부작용이 없는 함수
- 함수의 실행이 외부에 영향을 끼치지 않는 함수
- Thread safe하고, 병렬적인 계산이 가능하다.
- 순수 함수는 같은 입력 값을 넣었을 때 항상 같은 출력 값을 반환한다.

~~~
var z = 10;
function add(x, y){
	return x + y;
}
~~~
- 만약 add함수가 z변수에 접근한다면 더이상 순수 함수라고 볼 수 없다.

~~~
function add(x, y) {
    return x + y;
}
console.log(add(1, 2)); // prints 3
console.log(add(1, 2)); // still prints 3
console.log(add(1, 2)); // WILL ALWAYS print 3
~~~

> 함수형 프로그래밍은 부작용을 제거할 수 없다. 단지 그 부작용을 제어할 수 있을 뿐이다.   
> 왜냐하면 프로그램은 실제 세계와 맞닿는 부분이 존재하기 때문에 몇몇 부분은 비 순수할 수 밖에 없다.  
> 목표는 비 순수한 코드를 최소한으로 줄이는 것이고, 그것들을 순수 함수로부터 도려내서 별도 공간에 분리시키는 것이다.


### 불변성 / 변경 불가능성 (Immutability)
~~~
var x = 1;
x = x + 1;
~~~
- 수학에서 x 는 x + 1과 절대로 동일할 수 없다.
- 함수형 프로그래밍에서는 x = x + 1이 불가능하다.
- 함수형 프로그래밍에서는 변수가 없다. 다만 저장된 값(stored value)이 있다. (상수)
- 즉, x에 한번 값이 할당되면 그 값으로 계속 유지된다.

~~~
// simple loop construct
var acc = 0;
for (var i = 1; i <= 10; ++i)
    acc += i;
console.log(acc); // prints 55

// without loop construct or variables (recursion)
function sumRange(start, end, acc) {
    if (start > end)
        return acc;
    return sumRange(start + 1, end, acc + start)
}
console.log(sumRange(1, 10, 0)); // prints 55
~~~
- 함수형 프로그래밍은 반복을 하기 위해 for/while/do-while같은 반복문 구조를 사용하지 않고 재귀 함수를 사용한다.
- 반복문을 사용한 코드는 __변함__ (Mutability)을 요구한다.

> 불변에 대한 한가지 명확한 장점은, 만약 프로그램 내 변수에 접근을 해야할 일이 있을 때, 읽기 권한만 가진다.  
> 아무도 그 값을 수정할 수 없다는 뜻이다. 따라서 실수로 값이 바뀔 일이 없다.  
> 프로그램이 멀티 스레드 기반이라면, 다른 스레드가 그 값을 수정할 수 없다.  
> 그 값은 상수일 뿐이고, 만약 다른 스레드에서 그 값을 수정하려고 하면 기존 값으로부터 새로운 값을 만들어야 한다.


### 고차함수 (higher-order function)
- 함수라는 것은 1급 시민이다. 즉, 함수 또한 또 다른 값이다.
- 함수를 매개변수로 전달할 수 있다.
- 고차함수는 함수를 매개변수로 받을 뿐만 아니라 반환하기도 한다.
~~~
// 정규식 실행 함수를 매개변수로 받는다.
function validateValueWithFunc(value, parseFunc, type) {
    if (parseFunc(value))
        console.log('Invalid ' + type);
    else
        console.log('Valid ' + type);
}

// 정규식의 exec 함수를 반환
function makeRegexParser(regex) {
    return regex.exec;
}

var parseSsn = makeRegexParser(/^\d{3}-\d{2}-\d{4}$/);
var parsePhone = makeRegexParser(/^\(\d{3}\)\d{3}-\d{4}$/);

validateValueWithFunc('123-45-6789', parseSsn, 'SSN');
validateValueWithFunc('(123)456-7890', parsePhone, 'Phone');
validateValueWithFunc('123 Main St.', parseAddress, 'Address');
validateValueWithFunc('Joe Mama', parseName, 'Name');
~~~


### Closure (클로저)
- 함수에 대한 참조로 인해 계속 살아있는 함수의 스코프다.
> 함수가 생성될 때, 함수의 스코프 내에 존재하는 모든 변수는 함수의 생명기간에 접근이 가능  
> 함수는 참조가 남아있는 한 계속 존재

~~~
function grandParent(g1, g2) {
    var g3 = 3;
    return function parent(p1, p2) {
        var p3 = 33;
        return function child(c1, c2) {
            var c3 = 333;
            return g1 + g2 + g3 + p1 + p2 + p3 + c1 + c2 + c3;
        };
    };
}

var parentFunc = grandParent(1, 2); // returns parent()
var childFunc = parentFunc(11, 22); // returns child()
console.log(childFunc(111, 222)); // prints 738
// 1 + 2 + 3 + 11 + 22 + 33 + 111 + 222 + 333 == 738
~~~
![클로저 예](https://camo.githubusercontent.com/5b8df25d0b928c2ec8bf49ba2689c40e15818ff2/68747470733a2f2f63646e2d696d616765732d312e6d656469756d2e636f6d2f6d61782f3830302f312a307068543771494150567847374b58634c2d364235672e706e67)


### Currying(커링)


### 함수형 함수 (map, filter, fold)


### 참조 투명성


### Abstract Data Type (추상 데이터 타입)


### Monad (모나드)


# References
- [함수형 프로그래밍 패러다임이 주목받는 이유](http://qna.iamprogrammer.io/t/topic/487/8)
- [함수형 프로그래밍이라는 유령](http://www.cnet.co.kr/view/18272)
- [함수형 프로그래밍이 주목받는 세가지 이유](http://www.cnet.co.kr/view/6472)
- [프로그래밍 세계의 새로운 버즈워드-함수형 프로그래밍](http://www.cnet.co.kr/view/5892)
- [함수형 프로그래머가 되고 싶다고? Part1~6](https://github.com/FEDevelopers/tech.description/wiki/%ED%95%A8%EC%88%98%ED%98%95-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EA%B0%80-%EB%90%98%EA%B3%A0-%EC%8B%B6%EB%8B%A4%EA%B3%A0%3F-(Part-1))
