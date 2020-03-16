**Mircro Services**
1.	What are Micro Services?
2.	Challenges in working with MicroServices?
3.	Circuit breaker?
4.	Hysterix

**Java/Java 8 **
1.	Java Is pass by reference or pass by value
a.	Example: What will be the output of the below program?
`public class Example {`
    `String name;`

    `public static void main(String[] args) {`
        `Example example = new Example();`
        `example.name = "Manish";`
        `example.something(example);`
        `System.out.println(example.name);`
    `}`

    `public void something(Example example){`
        `example = new Example();`
    `}`

`}`

2.	Exception in inheritance 
a.	Example: Output of the below program
`public class Example {`

    `public static void main(String[] args) {`
        `Parent parent = new Child();`
        `try{`
            `parent.print();`
        `}catch (Exception e){`
            `System.out.println("Error occured");`
        `}`

    `}`

`}`

`class Parent{`
    `public void print(){`
        `System.out.println("Parent");`
    `}`
`}`

`class Child extends Parent{`
    `public void print() throws Exception{`
        `throw new Exception();`
    `}`
`}`

3.	Why use Lambda?
a.	What are Lambda Functions
4.	How to write a functional Interface?
a.	What are functional interfaces
5.	Predicate vs BiPredicate?
6.	How will you create your own exception?
7.	String vs String Builder vs String Buffer?
8.	How to create an immutable Class
9.	Default method in Interface
a.	Diamond Problem due to Default Method
10.	Deep and shallow cloning
11.	How to clone an object

**Spring**
1.	Scopes In Spring
2.	Two singleton beans of same class in Spring
3.	Spring singleton vs Java Singleton
4.	Prototype in a singleton
5.	PathVariable and Query Param
6.	How is resource not found handled?
7.	Spring Boot
8.	@Configuration

**Design Patterns**
1.	How can we break a singleton pattern
2.	Employee has a Database Connection in Constructor ??
a.	Example- is this a good design
`class Employee {`

    `DBConnection connection;`

    `public Employee(){`
        `connection = new DBConnection();`
    `}`
`}`

`class DBConnection{`
    `DBConnection(){`
        `//Connect to DB`
    `}`
    
`}`

3.	Factory/AbstractFactory - 
4.	Builder - 
5.	Adapter - 
6.	chain of responsibility

**Web Services**
1.	REST vs SOAP
2.	if Soap is more secure, then why use REST?
3.	How are you securing REST API?
4.	Post vs Put vs patch

**Data Structures**
1.	HashMap - Internal working?
a.	Custom object as key in HashMap (Same as 1, but asked indirectly)
b.	What datastructure are used in HashMap (Same as 1)
c.	What object is stored is Linked List in HashMap
2.	Lists
a.	ArrayList vs LinkedList - Basic
b.	When to use LinkedList instead of ArrayList
3.	HashSet internal working

**Problems**:
1.	Middle element of Linked List
a.	single traversal

2.	From a set of array, having unique numbers, find first pair, whose sum is equal to input. 
Example: 
Array: [2, 3, 6, 5, 4, 1], Sum = 7
Answer:  2,5

3.	Write a program for a Movie ticket queue manager. Below are the requirements:
Allowed denominations: 25, 50, 100 (Customers will bring only these 3 denominations)
Ticket Cost: 25
Initial Change: 0
a.	Given a queue and denominations present with customers, program should tell if we will be able to serve the entire queue or not.
Example: 25, 50, 25, 50 – True. Can be served
25, 100, 25, 50 – Cannot be served
b.	Write a program which will try to serve as many people as possible. (More details on this later if anyone wants to do this)
