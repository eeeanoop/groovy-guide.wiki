### Closures
`def someArray = [2, 3, 4, 2]
someArray.each { print it+" "}`

In the above example, the _.each_ method accepts a closure as an input argument. Groovy has a class called Closure. A closure by default accepts one argument called _it_ . Each method executes the closure for each element and passes it the element.

`someArray.each { explicitArgName -> print explicitArgName+"" }`

If required, a specific variable name can be specified as the input arguement instead of the implicit 'it' variable. 'each' method also has a return type which returns the collection itself. Hence the result shown as an array

`groovy> someArray.each { explicitArgName -> print explicitArgName+"" } 
 2342 
Result: [2, 3, 4, 2]`

***
Arrays in Groovy provides another method call eachWithIndex. This method takes a two argument closure as its argument
`someArray.eachWithIndex { n, ix -> 
    print "someArray[$ix] == $n" 
}`

`someArray[0] == 2
someArray[1] == 3
someArray[2] == 4
someArray[3] == 2
Result: [2, 3, 4, 2]`


