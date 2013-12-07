1) How can IoC be implemented in plain Java? i.e without using any frameworks?

2) Can we write try without catch or finally?

3) Is this code right:

   finally{
   }try{
   }catch(Exception e){
   }

4) What will be output of following code:
int a(){
 try{
    return 1;
}catch(Exception e){
return 2;
}finally{
return 3;
}
}

System.out.println(a());

5) What will be the output of the below code:
float f = 2.25;
   int i = 0;
   i = f;
   System.out.println("Value of i :"+i);

6) What is abstraction?

7) How do we achieve abstraction in Java?

8) What is encapsulation?

9) What is difference between String, StringBuffer and StringBuilder?

10) When to use an ArrayList and when to use a Map?

11) Searching is faster in arraylist or map?

12) Can we insert data in map using following keys:
a) null
b) ""

13) What are implicit objects of JSP?

14) Can we write a function inside scripplet tag?

15) Can we override service method of Servlet?

16) How does servlet identifies whether the request is get or post?

17) Can we have a constructor in an Abstract class? If yes, then why we can't instantiate them? If No, then why no?

18) What will be output of this code:
public class A{
   public A(){
    System.out.println("in constructor");
    this(1);
    }

    public A(int a){
      System.out.println(a);
    }
}

19) What will be output of this program:
class A{
 public A(){
   this();
}
}

20) Can we write the below code?
public class A{
   public A(){
   }

   public int A(){
   }
}

21) We have a class Employee as below:

public class Employee{
   int age;
   String firstName;
   String lastName;
}

We store 10 objects of this class in ArrayList. How can we sort them with in order of their increasing age?

22) Which function of Comparable interface is used to compare 2 objects?

23) What is difference between Comparable and Comparator interface?