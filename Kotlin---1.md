# Introduction to Kotlin

## Using Kotlin Compiler to run a program instead of running a program from IDE

### For Windows OS

1. Download Kotlin compiler from this link [Compiler](https://github.com/JetBrains/kotlin/releases/tag/v1.5.30)
2. Extract the Zip file
3. Navigate to path ` kotlin-compiler-1.5.30\kotlinc\bin` and open this path using command prompt
4. Type `kotlinc` and hit enter, you will see the compiler starting REPL mode.
5. 😄 Happy Exploration of Kotlin in REPL mode 😄 

***

## Hello World

1. Creat a file named as helloworld with the file extension `kt`

```kotlin
fun main() {
    println("Hello world")
}
````

`fun -> function`

Naming a function with the name `main` is special. Whenever the program is executed, automatically the main function will be invoked. 
It is an entry point to the program.,

***

## Coding conventions

1. Name kotlin file with Upper camel case with the file extension `kt`
2. If kotlin file contains more than one class and top level declarations then give meaningful file name.

### Class layout 
1. Property declarations and init block
2. Secondary constructor
3. Functions
4. Companion Object

### Property naming
1. All caps for `const`, immutable property.
2. Properties holding reference to singleton objects can use the same names as the object use.

### Backing property naming

```kotlin
class C {
    private val _elementList = mutableListOf<Element>()

    val elementList: List<Element>
         get() = _elementList
}
````
### Class header

```kotlin
class Person(
    id: Int,
    name: String,
    surname: String
) : Human(id, name),
    KotlinMaker { /*...*/ }
```

```kotlin
class MyFavouriteVeryLongClassHolder :
    MyLongHolder<MyFavouriteVeryLongClass>(),
    SomeOtherInterface,
    AndAnotherOne {

    fun foo() { /*...*/ }
}

```

### Comments

**Multiline comments**

```kotlin
/**
 * This is a documentation comment
 * on multiple lines.
 */
```

**Short comments**

```kotlin
/** This is a short documentation comment. */
```

**Comments with @param and @return**

```kotlin
/**
 * Returns the absolute value of the given [number].
 */
fun abs(number: Int) = number
```

***



