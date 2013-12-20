1) Why are String immutable in Java?

2) Where are Strings stored, cache or some other place for re-usability?

3) What will happen for these 2 lines:
   String s1 = "abc";
   String s2 = new String("abc");

4) Is Java pass by reference or pass by value?

5) What will be output of this program:
   class A{
   public static void main(String args[]){
      int i = 3;
      def(i);
      System.out.println(i);
   }

   public void def(int i){
    i = 4;
   }

6) What will be output of this one:
   class A{
   String firstName;
   public static void main(String args[]){
      int i = 3;
      A a = new A();
      a.firstName = "manish"
      def(a);
      System.out.println(a.firstName);
   }

   public void def(A a){
     a.firstName = "logan"
   }

7) Where are all the variable and objects stored?

8) What other places are there where data is stored in Java (like parameters that are passed in functions)?

9) Where are local variables used in a function are stored?

10) What is a singleton object?

11) How can we create a singleton class in Java?

12) Can we have instaces variables for a singleton class?

13) Why should we create a singleton class?

14) What is Prototype?

15) What is difference between request scope and prototype scope?

16) What are various scopes in Spring?

17) For Spring, what are the various configurations that we do in web.xml?

18) What is a filter?

19) What is a listener?

20) How to configure Spring security?

21) What are various types of Authentication providers in Spring security?

22) Explain UserDetailsService importance?

23) Can we keep track of how much time user was logged in using Listener?

24) If I want to forcefully logout a user, how can that be done?

25) What happens when a new object is created?

26) What is factory pattern?

27) How is BeanFactory used in Spring?

28) When are objects created in Spring?

29) What are advantages and dis-advantages of ArrayList?

30) What is difference between Comparable or Comparator?

31) How many objects are taken as parameter for Comparable interface?

32) If I want to add a Custom object as key to map, what should be done?

33) If I insert 5 objects in map, and then iterate it 3 times, what will be output?

34) Why order is not maintained in Map?

35) What is difference between REST and SOAP?

36) What is Mem-Cache?

37) How is data stored in Mem-cache?

38) How to make sure that data in mem-cache is always updated?

39) What is apache Lucene?