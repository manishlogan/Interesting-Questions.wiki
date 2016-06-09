1) class A{
   static{
         Sysout -> 1;
}

A(){
sysout -> 2;
}
}

class B extends A{
    static{
     sysout->3;
}

B(){
    sysout->4;
}
}

When we do this, what will be printed:
A a = new B();

2) Above classes are modified and one function is added in both the classes:
A{
   public display(){
      syso->a;   
}
}

B{
   public display(){
      syso->b;   
}
}

A a = new B();
a.display();
B b = new B();
b.display();

What will be the output?

3) A variable is added to both the classes:
A{
   int i = 10;
}

B{
   int i = 20;
}

A a = new B();
B b = new B();
syso->a.i, b.i;

What will be the output?

4) A function is added to B:
B{
    public show(){
    syso->showing;
}
}

A a = new B();
a.show();

What will be output?

5) What we need to do to access functions defined in B?

6) public method(List<Object> objects);

Can we call this using method(new List<String>());

7) How can we call is using a list of String?

8) What if super is used with wildcard, instead of extends?

9) There is an employee object, and we need to use it as Key in HashMap. What are the steps that we need to follow for this?

10) Implement equals and hashcode for employee.

12) What will happen if we do not override hashcode.

13) Should Employee Class be made immutable?

14) Is it good or compulsory for the key to be immutable?

15) What are various scopes of beans.

16) What is prototype?

17) What is the default scope?

18) What is singleton scope?

19) What is request scope?

20) For a singleton bean A:
class A{
  List<String> list = new ArrayList<String>();

  public void add(){
  list.add("a");
}
}

Inject bean A in bean B and C.

In B, a.add is called. Now, when in C, a.add will be called, list will be empty or will have size the element that was added by B in it.

21) What will happen if A in above problem had prototype scope.

22) A Singleton A, has a prototype B injected in it. 5 requests are made to A. How many objects will be created?

23) A Prototype A, has a singleton B injected in it. 5 requests are made to A. How many objects will be created?

24) Why can't we inject prototype in singleton?

25) A{
    synchronize m1(){
    };

    synchronize m2(){
}

main(){
   A a = new A();
  Thread 1 -> a.m1;
  Thread 2 -> a.m2;
}
}

What will happen?

26) What design patterns are you aware of?

27) Implement singleton.

28) What if I clone the singleton object?

29) Write a program which takes a String and an Integer, and prints the sequence of size that is passed with maximum occurrences.
Ex: (abcabab, 2) -> ab -> 3

30) Lambda:
1 2 3 4
M D M D
2 4 6 8

Find sum of all D's and M's using lambda expression, when all values are added in list.

30) What will be the return type of the function.

31) Write SQL to get manager id and count of employees below a manager.
table:
empid
managerid