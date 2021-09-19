# Introduction to Kotlin

## Using Kotlin Compiler to run a program instead of IDE

### Windows

1. Download Kotlin compiler from this link [Compiler](https://github.com/JetBrains/kotlin/releases/tag/v1.5.30)
2. Extract the Zip file
3. Navigat to path ` kotlin-compiler-1.5.30\kotlinc\bin` using command prompt
4. Type `kotlinc` and hit enter, you will see the compiler starts REPL mode.

***

## Hello World

1. Creat a file name helloworld with extension `kt`

```kotlin
fun main() {
    println("Hello world")
}
````

Naming function with the name `main` is special. It is an entry point to the Kotlin program.

***

## Coding conventions

1. Name kotlin file with Upper camel case with extension `kt`
2. If kotlin file contains more than one class and top level declarations then give meaningful name.

### Class layout 
1. Property declarations and init block
2. Secondary constructor
3. Functions
4. Companion Object

### Property names
1. All caps for `const`, immutable property.
2. Properties holding reference to singleton objects can use the same names as the object use.

### Backing properties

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

## Kotlin file Skeleton


