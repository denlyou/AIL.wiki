# Kotlin Language

## Reference > Basic > Basic Types

> http://kotlinlang.org/docs/reference/basic-types.html

### 코틀린 변수 선언
- var 변수명: 자료형
- 상수는 val

### 자료형
- 코틀린은 자바의 기본자료형(Primitive Type)이 업이 모두 참조(객체)타입

#### 숫자(Numbers)
- 정수 : Long(64-bit), Int(32), Short(16), Byte(8)
- 실수 : Double(64), Float(32)

##### Literal Constants
- 정수
  - 십진수(Decimals) : 123
  - Long타입의 경우 숫자 마지막에 `L`을 붙임 : 123456789L
  - 16진수(Hexadecimals)의 경우 맨앞에 `0x`를 붙임 : 0x2202
  - 2진수의 경우에는 맨앞에 `0b`를 붙임 : 0b00001011
  - 8진수는 지원하지 않음
- 실수
  - 기본은 Double타입, Float타입은 마지막에 `f`나 `F`를 붙임 : 12.3, 12.3f
  - 지수표현법은 마지막에 `e`를 사용해 표현 : 12.3e10

##### 언더스코어(`_`) 지원 (코틀린 1.1 이상에서)
- 숫자에는 영향을 미치지 않는다(숫자 자리수 구분과 같은 용도로 사용 가능)
```kotlin
val oneMillion = 1_000_000
val creditCardNumber = 1234_5678_9012_3456L
val socialSecurityNumber = 999_99_9999L
val hexBytes = 0xFF_EC_DE_5E
val bytes = 0b11010010_01101001_10010100_10010010
```
