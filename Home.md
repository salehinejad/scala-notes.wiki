Welcome to the scala-notes wiki!  

Some notes for Scala tutorial

## IntelliJ IDE Setup for Scala

### Making a New Project  
https://www.jetbrains.com/help/idea/2016.3/creating-and-running-your-scala-application.html

### Mac OS X Keymap  
https://resources.jetbrains.com/assets/products/intellij-idea/IntelliJIDEA_ReferenceCard_mac.pdf

###To compile:
`dir: ~/ws/scala_sandbox`  
`scalac src/main/scala/progscala2/introscala/upper1.scala`  
`scala -cp . progscala2.introscala.Upper <arguments>!`  


### Foreach  
`package progscala2.introscala`  
`object Upper {`  
  `def main(args: Array[String]) = {`  
    `args.map(_.toUpperCase()).foreach(printf("%s ", _))`  
    `println("")`  
  `}`  
`}`  

We can define a list like:  
`var l = List(1,5,3) //automatically its an Int list`  
`var l = List(1.0,5.6,3.0) //automatically its an double list`  
`var l = List('Hi',5,3) //automatically its an Any list`  

we can call each value like: l(1)  
or using a foreach:  
`l.foreach{println}`  

something more fun is to do an operation inside the foreach:  
    
`var sum = 0  //Int sum=0`  
`l.foreach(sum += _)  //sum up the values in the list l` 
`println(sum)`   
       

###mkString  
The mkString method that takes a single argument lets us specify the delimiter between the collection elements. There is another mkString meth‐ od that takes three arguments, a leftmost prefix string, the delimiter, and a rightmost suffix string. Try changing the code to use mkString("[", ", ", "]")

`package progscala2.introscala`  
`object Upper2 {  `  
  `def main(args: Array[String]) = {`  
    `val output = args.map(_.toUpperCase()).mkString(" ")`  
    `println(output)`  
  `}`  
`}`  



### variable declaration  
variable types: mutable (read-only) and not mutable (read-write)  
steps: declare keyword var/val then initialize
non-mutable: val stockPrice:Double = 200.0  
stockPrice=300 wont work  
immutable: val my_array: Array[String] = new Array(5) : evaluate right side at the point of definition  
val x = loop  // runs for ever until ctrl+c  
immutable:  var stockPrice: Double = 100.0  
then you can change it like: stockPrice = 200  
we can change the value but not the object (double)

def x = loop  
def loop: Boolean = loop  



Example with class: class Person(val name: String, var age: Int)  
name is immutable (`val`) but age is mutable (`var`)  
now we can assign values: `val p = new Person("Hojjat Salehinejad",29)`  
The fun part is to call the object name and age:  `p.name`  or `p.age`


###Ranges:  
The default type is Int.  
var a = 0 until 10 //excluding 10  
a(0) //prints 0  
var a = 0 to 10 //includes 10  
To change the type to Long(L), float(f), double(no need to declare; just use decimal like 10.4):  
var a = 1L to 10L by 3  // L is for long and by is the step size  
var a = 'a' to 'g' by 3  // char

(0 to 5) foreach (i => println(i))  

### Boolean Expressions
true false  // Constants  
!b  // Negation  
b && b  // Conjunction  
b || b  // Disjunction  
e<=e, e>=e, e==e,e!=e  


### Conditional Expressions  
It is used for expressions not statements:  
def abs(x: Int) = if (x >= 0) x else -x  
def and(x:Boolean,y:=>Boolean)=if(x)y else false  //2  
def and(x:Boolean,y:=>Boolean)=if(!x)false else y   
def or(x:Boolean.y:=>Boolean)=if(x) true else y  
def and (x:Boolean,y:Boolean) = if (x) y else false  //if we pass loop as y, it doesn't work; so the solution is to call y by name parameter as in //2  

### Functions

####Call itself:
`def factorial(n: Int): Int=`  
  `if (n==0) 1 else n*factorial(n-1)`  
`factorial(4)`  

####Tail Recursion with call itself:  
Int at the end of def is the result type.  
`def gcd(a: Int, b: Int): Int =`  
  `if (b==0) a else gcd(b, a%b)`  

Note: % is modulue!  


Tail recursion version of factorial:  
`object factorial_vanila{`  
  `def factorial(n: Int): Int={`  
    `def loop(acc:Int, n:Int): Int={`  
      `if (n==0) acc else loop(acc*n,n-1)`  
    `}`  
    `loop(1,n)`  
  `}`  
 `(0 to 5) foreach ( i => println(factorial(i)) )`  
`}`  

Tail-calls: if the last action of a function consists of calling a function (which might be the same), one stack frame would be sufficient for both functions.

### Partial Functions:  
`val pf1: PartialFunction[Any,String] = { case s:String => "YES" } //`  
`val pf2: PartialFunction[Any,String] = { case d:Double => "YES" } //`  
`val pf = pf1 orElse pf2 //`  
`def tryPF(x: Any, f: PartialFunction[Any,String]): String = // ` 
`try { f(x).toString } catch { case _: MatchError => "ERROR!" }`  
`def d(x: Any, f: PartialFunction[Any,String]) =   
f.isDefinedAt(x).toString``  
`println(" | pf1 - String | pf2 - Double | pf - All") //  
println("x | def? | pf1(x) | def? | pf2(x) | def? | pf(x)") println("++++++++++++++++++++++++++++++++++++++++++++++++++++++++++") List("str", 3.14, 10) foreach { x =>`  
  `printf("%-5s | %-5s | %-6s  | %-5s | %-6s  | %-5s | %-6s\n", x.toString,`  
    `d(x,pf1), tryPF(x,pf1), d(x,pf2), tryPF(x,pf2), d(x,pf), tryPF(x,pf))`  
`}`


### Newton Method for sqrt(x)
`object session{`  
  `def abs(x: Double) = if (x<0) -x else x` 

  `def isGoodEnough(guess: Double, x: Double) =`  
    `abs(guess * guess - x) < 0.001`  
  
  `def improve(guess: Double, x: Double)=`  
    `(guess + x / guess) / 2`  
  `def sqrtIter(guess: Double, x: Double): Double = `  
    `if (isGoodEnough(guess, x)) guess`  
    `else sqrtIter(improve(guess, x), x)`  

  
  `def sqrt(x: Double) = sqrtIter(1.0, x)`  
  
  `sqrt(3)`  
`}`  

### Nested Functions using Blocks  
Split up a task into many small functions. Trying to avoid name-space pollution by putting the auxiliary functions inside the main function. A block is in { ... } and is an expressions. Definitions inside a block are just visible inside the block; Definitions outside a block is visible inside a block, as long as there no shadowing (similar name inside the block).  
Example:  
`val x = 0`  
`def f(y: Int) = y +1`  
`val result = {`  
  `val x = f(3);`  
  `x * x`  
`} + x`  

In the above code the value of x is 16. In below sqrt is a block:  
`object session1{`  
  `def abs(x: Double) = if (x<0) -x else x`  

  `def sqrt(x: Double) = {`  
    `def isGoodEnough(guess: Double, x: Double) =`  
      `abs(guess * guess - x) < 0.001`  

    `def improve(guess: Double, x: Double) =`  
      `(guess + x / guess) / 2`  

    `def sqrtIter(guess: Double, x: Double):`    
      `if (isGoodEnough(guess, x)) guess`  
      `else sqrtIter(improve(guess, x), x)`  

    `sqrtIter(1.0, x)`  
  `}`  
  `sqrt(5)`  
`}`  

### Semicolons
Its optional at the end of a line. Use to separate more than one statements:  
val y=x+1;y*y


