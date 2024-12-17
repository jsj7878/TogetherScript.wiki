# 🩵 제네릭 타입의 위치에 따른 구체타입 결정시점

## 인터페이스 정의 시점에 제네릭 사용하기

```tsx
interface GenericInterface<Type> {
  value: Type;                 // 제네릭을 사용하는 속성
  fixedValue: string; 
  getValue: (arg: Type) => Type;  // 제네릭을 사용하는 함수
  greet: () => void;        
}

// 첫 번째 방식: number 타입으로 고정
const numberExample: GenericInterface<number> = {
  value: 42,                  // 제네릭 사용 (number 타입)
  fixedValue: "Hello",   
  getValue: (arg: number) => arg * 2, // 제네릭 함수
  greet: () => console.log("Hello, this is fixed!"),
};

console.log(numberExample.value);        // 42
console.log(numberExample.fixedValue);   // "Hello"
console.log(numberExample.getValue(21)); // 42
numberExample.greet();                   // "Hello, this is fixed!"
```

## 함수 호출 시점에 제네릭 사용하기

```tsx
interface GenericIdentityFn2 {
    // 함수 호출 시점에 타입이 결정
    <Type>(arg: Type): Type;
}
```

사용예시

```tsx
interface GenericFunctionInterface {
  value: string;                  
  fixedValue: number;             
  getValue: <Type>(arg: Type) => Type; // 제네릭을 사용하는 함수
  greet: () => void;              
}

// 두 번째 방식: 함수 호출 시점에 타입 결정
const dynamicExample: GenericFunctionInterface = {
  value: "Dynamic Example",       
  fixedValue: 123,                 
  getValue: (arg) => arg,            // 제네릭 타입은 호출 시 결정
  greet: () => console.log("Hello, dynamic world!"), 
};

console.log(dynamicExample.value);       // "Dynamic Example"
console.log(dynamicExample.fixedValue);  // 123

// getValue 메서드 호출 시점에서 타입을 동적으로 결정, 자동 타입 추론
console.log(dynamicExample.getValue(42));     // 42 (number)
console.log(dynamicExample.getValue("Hi"));   // "Hi" (string)
console.log(dynamicExample.getValue(true));   // true (boolean)

// greet 함수 호출
dynamicExample.greet();                      // "Hello, dynamic world!"
```