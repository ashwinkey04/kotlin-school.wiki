### Functions
The general syntax of a function in kotlin is the keyword `fun` followed by the function's name and the parameters inside paranthesis. 

```kotlin
fun sayHello(name: String): String{
    return("Hello $name!")
}
```

Functions can be treated just like variables in Kotlin in the following ways:
- Can assign to another variable
- Make a shorthand definition using the assignment operator (`=`) 

```kotlin
//Defining function shorthandedly with assignment operator
fun isTooHot(temperature: Int) = temperature > 30

fun main() {
    var isHotDuplicate = ::isTooHot //Assigning a reference of isTooHot function to another variable 
    println(isHotDuplicate(40)) //Using the duplicate function 
}
```
