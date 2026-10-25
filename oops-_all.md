
<h1>Core OOP Fundamentals — Java Interview Notes</h1><h2>1. What is OOP? Why use it?</h2><p><span>Object-Oriented Programming (OOP)</span> is a programming approach that organizes code around objects containing data and behavior.</p><ul><li><div><div><p><span>Why use it?</span> Code reusability, modularity, maintainability, and easier testing.</p></div></div></li><li><div><div><p>Four pillars: Encapsulation, Inheritance, Polymorphism, and Abstraction.</p></div></div></li></ul><h2>2. Class vs Object</h2><ul><li><div><div><p><span>Class:</span> Blueprint defining fields and methods.</p></div></div></li><li><div><div><p><span>Object:</span> Instance of a class created at runtime.</p></div></div></li></ul><div><div><pre dir="ltr"><code>class Car {
    String color;
    void drive() { System.out.println("Driving"); }
}

Car c = new Car();</code></pre></div></div><h2>3. State, Behavior, and Identity</h2><ul><li><div><div><p><span>State:</span> Data stored in fields, e.g., <code>color = "Red"</code>.</p></div></div></li><li><div><div><p><span>Behavior:</span> Actions performed by methods, e.g., <code>drive()</code>.</p></div></div></li><li><div><div><p><span>Identity:</span> Distinguishes one object from another, even if their data is identical.</p></div></div></li></ul><h2>4. Instance vs Local vs Static Variables</h2><ul><li><div><div><p><span>Instance variable:</span> Belongs to an object; each object has its own copy.</p></div></div></li><li><div><div><p><span>Local variable:</span> Declared inside a method or block; must be initialized before use.</p></div></div></li><li><div><div><p><span>Static variable:</span> Belongs to the class; shared among its instances.</p></div></div></li></ul><div><div><pre dir="ltr"><code>class Employee {
    String name;                 // Instance
    static String company;       // Static

    void work() {
        int hours = 8;           // Local
    }
}</code></pre></div></div><h2>5. Constructors and Object Initialization</h2><p>A <span>constructor</span> initializes an object when it is created using <code>new</code>. It has the same name as the class and no return type.</p><div><div><pre dir="ltr"><code>class Student {
    String name;

    Student(String name) {
        this.name = name;
    }
}</code></pre></div></div><h2>6. Default vs Parameterized Constructor</h2><ul><li><div><div><p><span>Default constructor:</span> Compiler-provided, no-argument constructor when you declare no constructors.</p></div></div></li><li><div><div><p><span>Parameterized constructor:</span> Accepts arguments to initialize an object.</p></div></div></li><li><div><div><p>If you declare any constructor, Java does <span>not</span> automatically provide the no-argument constructor.</p></div></div></li></ul><div><div><pre dir="ltr"><code>Student() { }                    // No-argument constructor
Student(String name) { }         // Parameterized constructor</code></pre></div></div><p><span>Interview tip:</span> A default constructor is specifically compiler-generated; a manually written no-argument constructor is not technically a default constructor.</p><h2>7. Constructor Chaining Using <code>this()</code> and <code>super()</code></h2><ul><li><div><div><p><code>this()</code> calls another constructor in the same class.</p></div></div></li><li><div><div><p><code>super()</code> calls a constructor of the immediate parent class.</p></div></div></li><li><div><div><p>In traditional Java syntax, either must be the first constructor statement.</p></div></div></li><li><div><div><p>You cannot use both as separate first statements in the same constructor.</p></div></div></li></ul><div><div><pre dir="ltr"><code>class Animal {
    Animal(String name) { }
}

class Dog extends Animal {
    Dog() {
        this("Buddy");
    }

    Dog(String name) {
        super(name);
    }
}</code></pre></div></div><h2>8. Initialization Order</h2><p>For a typical Java object, the order is:</p><ol><li><div><div><p>Static fields and static blocks, once per class initialization.</p></div></div></li><li><div><div><p>Instance fields and instance initializer blocks, in textual order.</p></div></div></li><li><div><div><p>Parent-class instance initialization and constructor execution before the child constructor body.</p></div></div></li><li><div><div><p>Child-class instance initialization and constructor body.</p></div></div></li></ol><p><span>Remember:</span> The superclass constructor executes before the subclass constructor body. Static initialization follows class initialization order.</p><h2>9. Object References, Creation, and Assignment</h2><ul><li><div><div><p><code>new</code> creates an object and returns a reference to it.</p></div></div></li><li><div><div><p>A reference variable holds the reference, not the object itself.</p></div></div></li><li><div><div><p>Assigning one reference to another makes both refer to the same object.</p></div></div></li></ul><div><div><pre dir="ltr"><code>Student s1 = new Student();
Student s2 = s1;

s2.name = "Amit";
System.out.println(s1.name); // Amit</code></pre></div></div><p>Both variables refer to the same object. Changing the object through either reference is visible through the other.</p><h2>10. Procedural vs Object-Oriented Programming</h2><div><div>
Procedural programming | Object-oriented programming
-- | --
Organized around functions | Organized around objects
Data and functions are often separate | Data and behavior are grouped together
Focuses on procedures and steps | Focuses on objects and their interactions
Example: C | Example: Java

</div></div><p><span>Interview point:</span> Java is primarily object-oriented, but it also supports primitive types and static methods, so not everything in Java is an object.</p><div></div>