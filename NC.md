1) 
class GC{
   public Object fun(){
      Object o = new Float(3.2F);
      Object[] oAr = new Object[1];
      aAr[0] = o;
      o = null;    //line 6
      oAr[0] = null;    //line 7
      oAr = null;    //line 8
      return o;     //line 9
}
}
When will the float object be eligible for garbage collection?

2) TreeSet<String> map = new TreeSet<String>();
map.add("one");
map.add("two");
map.add("three");
map.add("four");
map.add("one");
Iterator<String> iterator = TreeSet.iterator():
while(iterator.hasNext()){
   System.out.println(iterator.next());
}

What will be the output of the program?

3) public interface Foo{
   int k =4;  //line 2
}

which of the below options is equivalent to line 2?
a) final int k = 4;
b) public int k = 4;
c) volatile int k = 4;
d) transient int k = 4;

4) public interface Foo{
   boolean myBoolean();
   int myInt();
}

Which of the below are correct:
a) public interface Bar implements Foo{};
b) public class FooImpl implements Foo{};
c) public class FooImpl extends Foo{};
d) public abstract class FooImpl implements Foo{};

5) void function(){
   try{
      System.out.print("ABC ");
   }finally{
    System.out.print("XYZ");
}
}

What will be the output?
a) ABC
b) XYZ
c) Compilation error
d) ABC XYZ

6) class F{
   void int f(String s){

}
}

class NPETest{
   void test(F f, String s){
   f.f(s.trim());   //line 1
}
}

When the function test on NPETest is called, it throws NullPointerException at line 1. Which of the following might have caused that?
a) f
b) s

5) Inner class program

6) void a(){
 int[] array = {3,4,5,6}
 int[] arr2 = changeArr(array);

System.out.print(array[0] + array[1] + array[2] + array[3]);
System.out.print(arr2[0] + arr2[1] + arr2[2] + arr2[3]);
}

int[] changeArr(int[] arr){
   arr[2] = 10;
   return arr;
}

What will be the output of the program?

7) Which will create an int array?
a) int[] arr = (1,2,3);
b) int[] arr =  {"1","2","3"};
c) int[][] arr = {1,2,3};
d) int[] arr = {1,2,3};

8) A class Employee is as below:
class Employee{
   int empId;
   String empName;
   Date dob;
}

Convert Employee class to immutable.

9) Why to override equals and hashcode.
10) what if equals is overriden and hashcode is not.
11) Concurrent request example
12) TreetSet with Employee

13) TreeSet with Employee, without comparable and comparator
Which line will throw error:
1. TreeSet<Employee> set = new TreeSet<Employee>();
2. set.add(new Employee());
3. set.add(new Employee());
4. set.add(new Employee());

14) What does final Employee e = new Employee(); mean?

15) Have you ever looked into outofmemory.

16) what are memory leaks.

17) When an object is created, in which memory is it stored.

18) What is stored in permgen.

19) SQL Emp, manager, department

19) If hashset instead of treeset.

20) What if insertion order is to be maintained.

21) How does linkedhashset work internally.

22) List<Employee> emp = new ArrayList<EmployeeSubClass>(); - will this work

23) What do we need to do to make it work.

24) Whats difference between extends and super.

25) An application depends on two jars, both have a class with same name and package. The application needs to load one class from one jar in one scenario, and another from another jar in second scenario. How can this be achieved.