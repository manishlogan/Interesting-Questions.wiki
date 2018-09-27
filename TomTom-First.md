1. Can you help me understand how Angular works.
2. What other UI frameworks do you have exposure with.
3. What difference do you find in Angular and ReactJS.
4. If you've to develop an application, where user can create questions and vote for questions, what will be your approach for the same?
5. If we want some weight to be attached to up and down votes, what changes will you make.
6. If we have a class Hiearchy, with A on top, B and C extends A, D extends B. Now we want to ensure that at any time, one and only one instance of a Class is created. How will you design you system.
Example: we can have 1 instance of A and 1 instance of B,but if we create another instance of B, we should get exception.
7. What if we do not have control on how a new person will create class E. How will do fix the issue now?
8. In your rest architecture, if you're having a controller, which is calling service, which is calling DAO layer, and an exception is thrown at DAO layer, then how will you handle it?
9. Do you think it's a good practice to expose SQL exception to service layer?
10. If the exception is sent upto controller, and controller advice is executed, will it be a single thread executing these things, or a different thread will execute Controller Advice.
11. If we have a class, in which we pass two string values. The constructor has following code:
public A(String fileName, String jdbcUrl){
      IS= new InputStream(fileName);
      conn = new Connection();
}

Now, if second call fails, then when will IS be eligible for garbage collection?
12. Is there a better way to handle this?
13. What about testing this? Can you now test this class?