### 시작하기 앞서

이렇게 계속 이 두 가지의 차이를 접하다 보니 확실하게 두 가지의 차이에 대해서 알아보고 싶어졌다.

타입스크립트에는 "**타입**"을 정의하는 데 두 가지 방식이 존재한다: "**type**", "**interface**" 

### type = 타입 별칭 (type **aliases)**

내가 새롭게 만드는 타입이나 기존 타입들에게 닉네임을 붙여주는 느낌으로 사용한다.

### interface

object가 따라야만 하는 규칙 또는 요구사항의 집합으로 취급한다.

### type 과 interface 의 차이

1. 원시 타입
    - type 은 원시 타입에 대한 타입 별칭을 만들 수 있다.
    
    ```tsx
    type MyNumber = number;
    ```
    
    - interface 는 원시타입을 정의하는 용도로 사용할 수 없다.

1. 유니온 타입 & 교차 타입
    - type 으로 정의한 모습
    
    ```tsx
    type MyUnionType = number | string;
    ```
    
    - interface는 union 타입을 직접적으로 표현하는 용도로도 사용되지 않는다.

1. 함수
    - type으로 함수를 정의한 모습
    
    ```tsx
    type MyFunctionType = (arg1: number, arg2: string) => boolean;
    ```
    
    - interface 로 함수를 정의한 모습
    
    ```tsx
    interface MyFunctionInterface {
      (arg1: number, arg2: string): boolean;
    }
    ```
    
    ### 여기서 잠깐!! 호출 시그니처에 대해 자세히.
    
    ### **호출 시그니쳐**
    
    호출 시그니쳐(Call Signature)는 함수 타입 표현식과 동일하게 함수의 타입을 별도로 정의하는 방식입니다.
    
    ```tsx
    type Operation2 = {
      (a: number, b: number): number;
    };
    
    const add2: Operation2 = (a, b) => a + b;
    const sub2: Operation2 = (a, b) => a - b;
    const multiply2: Operation2 = (a, b) => a * b;
    const divide2: Operation2 = (a, b) => a / b;
    ```
    
    자바스크립트에서는 함수도 객체이기 때문에, 위 코드처럼 객체를 정의하듯 함수의 타입을 별도로 정의할 수 있습니다.
    
    참고로 이때 다음과 같이 호출 시그니쳐 아래에 프로퍼티를 추가 정의하는 것도 가능합니다. 이렇게 할 경우 함수이자 일반 객체를 의미하는 타입으로 정의되며 이를 하이브리드 타입이라고 부릅니다.
    
    ```tsx
    type Operation2 = {
      (a: number, b: number): number;
      name: string;
    };
    
    const add2: Operation2 = (a, b) => a + b;
    
    add2(1, 2); // 3
    add2.name; // "add2" 
    ```
    
    ```tsx
    type Operation2 = {
      (a: number, b: number): number;
      (a: string, b: string): string;
      name: string;
    };
    
    const operation: Operation2 = ((a: number | string, b: number | string) => {
      return (a as string) + (b as string); // 강제로 string으로 처리
    }) as Operation2;
    
    console.log(operation("!23", "12312"));
    console.log(operation(23, 123312));
    console.log(operation.name);
    ```
    
    - 위처럼 되면 오버로딩이 되는 것으로 보임.

1. 선언 병합
    - interface 를 사용하는 경우 → 인터페이스는 두 가지 속성이 있도록 병합시켜준다.
    
    ```tsx
    interface Person {
      name: string;
    }
    
    interface Person {
      age: number;
    }
    ```
    
    - type 은 선언 병합을 지원해주지 않는다. → 겹치는 경우 에러 발생.
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/f3712c5b-02e6-4029-9dad-f633d7b71a99/690f23b9-fa83-4bb4-bf86-aaa724952669/image.png)
    

1. extends 와 교차 타입
    - 두 방법 모두 유사한 결과를 만들 수 있지만, 다른 부분이 존재한다.
    
    ```
    interface D {
        tip: number;
    }
    
    interface DB extends D {
        tip: string; // extends 는 확장한 타입에 기존 속성을 선언하면
    }							   // 에러가 발생한다.
    
    type C  = {
        tip : number;
    }
    
    type CD = C & {
        tip : string; // type & 은 에러가 발생하지는 않는다. 하지만..
    }
    ```
    
    - 아래 type & 방법의 tip 속성의 타입은 number 도 string 도 아닌 never 가 된다. 서로 호환되지 않기 때문. ( 선언할 때 새롭게 추가되는 속성에 대해 미리 알 수 없기 때문에 에러가 발생하지는 않는다. )

1. Computed Property Name 사용
    - type 에서는 사용 가능하지만 interface 에서는 사용할 수 없다.
    - **Computed Property Name**은 객체의 속성을 동적으로 생성하거나 계산된 속성 이름을 사용하는 강력한 기능이다.
    
    ```tsx
    type names = 'firstName' | 'lastName';
    
    type NameTypes = {
      [key in names]: string;
    }
    
    const yk: NameTypes = { firstName: 'yuki', lastName: 'kim' };
    
    interface NameInterface {
      [key in names]: string; // error
    }
    ```
    
    - 인터페이스는 **런타임에서 동적으로 키를 계산하는 기능**은 포함되지 않는다.
    - 맵드 타입을 쓸 수 없음.

### **언제 type vs. interface를 사용하는가**

### Type

1. number, string, arrray와 같은 자료형에 대한 타입을 정의해야 하는 경우
2. Union type, Intersection type을 정의해야 하는 경우 (사용자 정의가 필요한 경우)

### Interface

1. object의 타입을 정의해야 하는 경우
    
    (일단 interface 용어 자체가 object및 class와 친숙하고, 공식문서에서도 해당 타입은 type보다는 interface를 권장하고 있다.)
    
2. 같은이름의로의 확장이 필요한 경우
3. 라이브러리를 만든다던가 API에 대한 타입을 정의해야 하는 경우

확장이 불가능한 타입을 선언하려면 type-alias를 사용하면 되고, 확장이 가능한 타입을 선언하려면 선언 병합이 가능한 interface를 사용하면 된다.

이외에도 여러 글들이 있다.

[[[TypeScript] 타입스크립트 interface vs. type](https://cdragon.tistory.com/entry/TypeScript-%ED%83%80%EC%9E%85%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-interface-vs-type)](https://cdragon.tistory.com/entry/TypeScript-%ED%83%80%EC%9E%85%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-interface-vs-type)

**어떤 것이 더 좋다 라는 여러가지 견해가 있는 것으로 보인다. 그렇기 때문에 어떤 것을 사용할 지 팀에서 정하여 컨벤션으로 정할 필요가 있어 보인다.**