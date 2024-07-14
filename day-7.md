# C++ Beginner to Advanced Series: Day 7

**Day 7: Object-Oriented Programming (OOP) in C++**

## Table of Contents

1. **Introduction to Object-Oriented Programming (OOP)**
   - What is OOP?
   - Benefits of OOP
   - Key Concepts of OOP

2. **Classes and Objects**
   - Defining Classes
   - Creating Objects
   - Member Functions and Data Members
   - Access Specifiers

3. **Constructors and Destructors**
   - What are Constructors?
   - Types of Constructors
   - Destructors in C++
   - Example: Constructors and Destructors in Action

4. **Inheritance**
   - Understanding Inheritance
   - Types of Inheritance
   - Base and Derived Classes
   - Access Control in Inheritance
   - Example: Inheritance in C++

5. **Polymorphism**
   - What is Polymorphism?
   - Compile-Time vs. Run-Time Polymorphism
   - Function Overloading
   - Operator Overloading
   - Virtual Functions and Abstract Classes

6. **Encapsulation and Abstraction**
   - Understanding Encapsulation
   - Data Hiding
   - Abstraction in C++
   - Example: Using Encapsulation and Abstraction

7. **Advanced OOP Concepts**
   - Multiple Inheritance
   - Abstract Classes and Interfaces
   - Friend Classes and Functions
   - Static Members

8. **Practical Example: Building a Simple Library Management System**
   - Requirements
   - Designing Classes
   - Implementation
   - Conclusion

9. **Conclusion and What’s Next?**

---

## 1. Introduction to Object-Oriented Programming (OOP)

### What is OOP?

Object-Oriented Programming (OOP) is a programming paradigm that uses "objects" to design applications and computer programs. It utilizes concepts such as encapsulation, inheritance, and polymorphism to create models based on the real world.

### Benefits of OOP

- **Modularity:** OOP enables breaking down a program into smaller, manageable parts (objects).
- **Reusability:** Code can be reused across different parts of an application or in different projects.
- **Scalability:** Facilitates building large systems by allowing multiple developers to work on different objects simultaneously.
- **Maintainability:** Changes made to one part of the system have minimal impact on others.

### Key Concepts of OOP

1. **Encapsulation**
2. **Abstraction**
3. **Inheritance**
4. **Polymorphism**

---

## 2. Classes and Objects

### Defining Classes

In C++, a class is a blueprint for creating objects. It encapsulates data for the object and methods to manipulate that data.

```cpp
class Car {
public:
    // Data members
    string brand;
    int year;

    // Member function
    void display() {
        cout << "Brand: " << brand << ", Year: " << year << endl;
    }
};
```

### Creating Objects

Once a class is defined, you can create objects (instances of the class).

```cpp
Car car1; // Creating an object
car1.brand = "Toyota";
car1.year = 2020;
car1.display(); // Output: Brand: Toyota, Year: 2020
```

### Member Functions and Data Members

Member functions are functions defined inside a class and can access its data members.

```cpp
class Car {
public:
    string brand;
    int year;

    void display() {
        cout << "Brand: " << brand << ", Year: " << year << endl;
    }
};
```

### Access Specifiers

Access specifiers determine the visibility of class members. The main access specifiers in C++ are:

- **public:** Members are accessible from outside the class.
- **private:** Members are not accessible from outside the class.
- **protected:** Members are accessible in the class and derived classes.

```cpp
class Car {
private:
    string brand;
public:
    int year;

    void setBrand(string b) {
        brand = b;
    }

    void display() {
        cout << "Brand: " << brand << ", Year: " << year << endl;
    }
};
```

---

## 3. Constructors and Destructors

### What are Constructors?

A constructor is a special member function that is automatically called when an object is created. It initializes the object’s data members.

### Types of Constructors

1. **Default Constructor:** No parameters.

    ```cpp
    Car() {
        brand = "Unknown";
        year = 0;
    }
    ```

2. **Parameterized Constructor:** Accepts parameters to initialize an object.

    ```cpp
    Car(string b, int y) {
        brand = b;
        year = y;
    }
    ```

### Destructors in C++

A destructor is a special member function that is called when an object goes out of scope or is deleted. It is used to release resources.

```cpp
~Car() {
    // Clean up resources if needed
}
```

### Example: Constructors and Destructors in Action

```cpp
class Car {
public:
    string brand;
    int year;

    // Default Constructor
    Car() {
        brand = "Unknown";
        year = 0;
    }

    // Parameterized Constructor
    Car(string b, int y) {
        brand = b;
        year = y;
    }

    // Destructor
    ~Car() {
        cout << "Destroying Car object: " << brand << endl;
    }

    void display() {
        cout << "Brand: " << brand << ", Year: " << year << endl;
    }
};

int main() {
    Car car1("Toyota", 2020);
    car1.display();
    
    Car car2;
    car2.display();
    
    return 0;
}
```

---

## 4. Inheritance

### Understanding Inheritance

Inheritance is a mechanism in OOP that allows one class to inherit the properties and behavior (methods) of another class. The class that is inherited from is called the base class, and the class that inherits is called the derived class.

### Types of Inheritance

1. **Single Inheritance:** One base class, one derived class.
2. **Multiple Inheritance:** One derived class inherits from multiple base classes.
3. **Multilevel Inheritance:** A derived class inherits from another derived class.
4. **Hierarchical Inheritance:** Multiple derived classes inherit from a single base class.
5. **Hybrid Inheritance:** A combination of two or more types of inheritance.

### Base and Derived Classes

```cpp
class Vehicle {
public:
    string type;
    void displayType() {
        cout << "Vehicle type: " << type << endl;
    }
};

class Car : public Vehicle { // Car is derived from Vehicle
public:
    int year;
    void display() {
        cout << "Car type: " << type << ", Year: " << year << endl;
    }
};
```

### Access Control in Inheritance

When inheriting classes, access specifiers (public, private, protected) determine how base class members can be accessed by the derived class.

- **Public Inheritance:** Public members remain public, and protected members remain protected.
- **Private Inheritance:** All inherited members become private.
- **Protected Inheritance:** Public and protected members remain protected.

### Example: Inheritance in C++

```cpp
class Vehicle {
public:
    string type;
    void displayType() {
        cout << "Vehicle type: " << type << endl;
    }
};

class Car : public Vehicle {
public:
    int year;
    void display() {
        cout << "Car type: " << type << ", Year: " << year << endl;
    }
};

int main() {
    Car car;
    car.type = "Sedan";
    car.year = 2020;
    car.display();
    return 0;
}
```

---

## 5. Polymorphism

### What is Polymorphism?

Polymorphism is the ability of a function to take many forms. In C++, polymorphism allows methods to do different things based on the object it is acting upon.

### Compile-Time vs. Run-Time Polymorphism

- **Compile-Time Polymorphism:** Achieved through function overloading and operator overloading.
- **Run-Time Polymorphism:** Achieved through inheritance and virtual functions.

### Function Overloading

Function overloading allows creating multiple functions with the same name but different parameters.

```cpp
class Math {
public:
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
};
```

### Operator Overloading

Operator overloading allows redefining the way operators work for user-defined types.

```cpp
class Complex {
public:
    double real, imag;

    Complex operator + (const Complex& obj) {
        Complex temp;
        temp.real = real + obj.real;
        temp.imag = imag + obj.imag;
        return temp;
    }
};
```

### Virtual Functions and Abstract Classes

A virtual function is a member function that you expect to override in derived classes. It is declared using the keyword `virtual`.

An abstract class is a class that cannot be instantiated and is typically used as a base class. It contains at least one pure virtual function.

```cpp
class Shape {
public:
    virtual void draw() = 0; // Pure virtual function
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing Circle" << endl;
    }
};
```

---

## 6. Encapsulation and Abstraction

### Understanding Encapsulation

Encapsulation is the bundling of data and methods that operate on that data within

 one unit, typically a class. This restricts direct access to some of the object's components.

### Data Hiding

Encapsulation provides data hiding by making the data members private or protected and only allowing access through public methods.

### Abstraction in C++

Abstraction is the concept of hiding complex implementation details and showing only the essential features of the object.

```cpp
class Account {
private:
    double balance;

public:
    Account(double initialBalance) : balance(initialBalance) {}

    void deposit(double amount) {
        balance += amount;
    }

    double getBalance() {
        return balance;
    }
};
```

### Example: Using Encapsulation and Abstraction

```cpp
class BankAccount {
private:
    string owner;
    double balance;

public:
    BankAccount(string name) : owner(name), balance(0.0) {}

    void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }

    double getBalance() {
        return balance;
    }

    void display() {
        cout << "Owner: " << owner << ", Balance: " << balance << endl;
    }
};

int main() {
    BankAccount account("Alice");
    account.deposit(500);
    account.display();
    
    return 0;
}
```

---

## 7. Advanced OOP Concepts

### Multiple Inheritance

In C++, a derived class can inherit from multiple base classes. This can be useful but also leads to complexity, especially the "Diamond Problem."

```cpp
class A {
public:
    void display() {
        cout << "Class A" << endl;
    }
};

class B : public A {};
class C : public A {};

class D : public B, public C {};
```

### Abstract Classes and Interfaces

An abstract class is a class that cannot be instantiated and can contain pure virtual functions, which must be implemented by derived classes.

```cpp
class AbstractShape {
public:
    virtual void draw() = 0; // Pure virtual function
};

class Square : public AbstractShape {
public:
    void draw() override {
        cout << "Drawing Square" << endl;
    }
};
```

### Friend Classes and Functions

A friend class or function can access private and protected members of another class.

```cpp
class B; // Forward declaration

class A {
public:
    void display(B& obj);
};

class B {
private:
    int data = 10;

    friend void A::display(B& obj);
};

void A::display(B& obj) {
    cout << "Data: " << obj.data << endl;
}
```

### Static Members

Static members are shared among all instances of a class. They are declared using the `static` keyword.

```cpp
class Counter {
public:
    static int count;

    Counter() {
        count++;
    }
};

int Counter::count = 0;

int main() {
    Counter c1, c2;
    cout << "Count: " << Counter::count << endl; // Output: Count: 2
    return 0;
}
```

---

## 8. Practical Example: Building a Simple Library Management System

### Requirements

We will create a simple Library Management System that can manage books and members of the library. The system will allow adding new books, viewing all books, and checking out books.

### Designing Classes

1. **Book Class:**
   - Attributes: title, author, ISBN, isAvailable
   - Methods: displayDetails, checkOut, returnBook

2. **Member Class:**
   - Attributes: name, memberID
   - Methods: borrowBook, returnBook

3. **Library Class:**
   - Attributes: list of books, list of members
   - Methods: addBook, displayBooks, registerMember

### Implementation

```cpp
#include <iostream>
#include <vector>
using namespace std;

class Book {
public:
    string title;
    string author;
    string ISBN;
    bool isAvailable;

    Book(string t, string a, string i) : title(t), author(a), ISBN(i), isAvailable(true) {}

    void displayDetails() {
        cout << "Title: " << title << ", Author: " << author << ", ISBN: " << ISBN
             << ", Available: " << (isAvailable ? "Yes" : "No") << endl;
    }

    void checkOut() {
        isAvailable = false;
    }

    void returnBook() {
        isAvailable = true;
    }
};

class Member {
public:
    string name;
    int memberID;

    Member(string n, int id) : name(n), memberID(id) {}

    void borrowBook(Book& book) {
        if (book.isAvailable) {
            book.checkOut();
            cout << name << " borrowed " << book.title << endl;
        } else {
            cout << book.title << " is not available." << endl;
        }
    }

    void returnBook(Book& book) {
        book.returnBook();
        cout << name << " returned " << book.title << endl;
    }
};

class Library {
private:
    vector<Book> books;
    vector<Member> members;

public:
    void addBook(Book book) {
        books.push_back(book);
    }

    void displayBooks() {
        for (auto& book : books) {
            book.displayDetails();
        }
    }

    void registerMember(Member member) {
        members.push_back(member);
    }
};

int main() {
    Library library;
    library.addBook(Book("1984", "George Orwell", "123456789"));
    library.addBook(Book("Brave New World", "Aldous Huxley", "987654321"));

    library.displayBooks();

    Member alice("Alice", 1);
    alice.borrowBook(library.books[0]);

    library.displayBooks();

    alice.returnBook(library.books[0]);

    library.displayBooks();

    return 0;
}
```

---

## 9. Conclusion and What’s Next?

In this session, we explored the fundamentals of Object-Oriented Programming in C++. We covered essential concepts such as classes, objects, encapsulation, inheritance, polymorphism, and advanced OOP concepts. Understanding these principles will provide a solid foundation for developing complex applications in C++.

### What’s Next?

In the next session, we will dive into **Templates and the Standard Template Library (STL)**, which are crucial for writing generic and efficient C++ code.

---

Feel free to ask if you want to expand on any specific section or need additional examples!