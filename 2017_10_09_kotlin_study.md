### Representation(재표현?)
- 자바(JVM)에서 숫자를 저장할때는 primitive타입으로 저장함
- nullable Number Reference(ex> Int?) 또는 generic을 사용하려면 boxed 타입을 사용한다
- 숫자타입을 박싱하면 값의 동등성(preserves equality)은 유지되나 참조 동일성(preserve identity)은 유지되지 않음

```kotlin
fun representation(){
	val a: Int = 10000
	print("a === a : " + (a === a)) // true 
	print("a == a : " + (a == a)) // true
	val boxedA: Int? = a
	val anotherBoxedA: Int? = a
	print("boxedA === anotherBoxedA" + (boxedA === anotherBoxedA) ) // false
	print("boxedA == anotherBoxedA" + (boxedA == anotherBoxedA) ) // true
}
```

### 명시적 형변환
- 자바에서 작은 범위 타입을 큰 범위 타입에 대입하면 자동으로 형변환을 하지만
- 코틀린에서는 error , 명시적으로 형변환을 해야한다
```kotlin
fun typecasting(){
	val b: Byte = 1
	// val i: Int = b // ERROR
	val i: Int = b.toInt() 
}
```
- 모든 숫자 타입은 다음의 형변환 메소드를 가짐
  - toByte(): Byte
  - toShort(): Short
  - toInt(): Int
  - toLong(): Long
  - toFloat(): Float
  - toDouble(): Double
  - toChar(): Char

### 연산자(Operations)
- 비트 연산자 (Int와 Long만 가능)
  - shl(bits) – signed shift left (Java's <<)
  - shr(bits) – signed shift right (Java's >>)
  - ushr(bits) – unsigned shift right (Java's >>>)
  - and(bits) – bitwise and
  - or(bits) – bitwise or
  - xor(bits) – bitwise xor
  - inv() – bitwise inversion

