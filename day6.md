## Day 6: C++ Intermediate to Advanced Concepts

### Objectives
- Dive deeper into advanced C++ features.
- Explore smart pointers and memory management.
- Understand exception handling.
- Learn about file I/O operations.

### Table of Contents

1. **Smart Pointers**
   - Unique Pointers
   - Shared Pointers
   - Weak Pointers

2. **Exception Handling**
   - Try, Catch, and Throw
   - Custom Exceptions

3. **File I/O Operations**
   - Reading from Files
   - Writing to Files
   - File Streams

4. **Practical Exercises**
   - Smart Pointer Implementation
   - Exception Handling Scenarios
   - File I/O Tasks

5. **Further Learning Resources**

---

## 1. Smart Pointers

### 1.1 Unique Pointers

**Definition:**
`std::unique_ptr` is a smart pointer that owns and manages another object through a pointer and disposes of that object when the `unique_ptr` goes out of scope. It cannot be copied, only moved.

**Example:**

```cpp
#include <iostream>
#include <memory>
using namespace std;

class MyClass {
public:
    MyClass() { cout << "Constructor called" << endl; }
    ~MyClass() { cout << "Destructor called" << endl; }
};

int main() {
    unique_ptr<MyClass> ptr = make_unique<MyClass>();
    // Automatic cleanup when ptr goes out of scope
    return 0;
}
```

### 1.2 Shared Pointers

**Definition:**
`std::shared_ptr` is a smart pointer that maintains shared ownership of an object. Multiple `shared_ptr` instances can point to the same object.

**Example:**

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main() {
    shared_ptr<int> ptr1 = make_shared<int>(42);
    {
        shared_ptr<int> ptr2 = ptr1; // Shared ownership
        cout << *ptr2 << endl; // Output: 42
    }
    cout << *ptr1 << endl; // Output: 42
    return 0;
}
```

### 1.3 Weak Pointers

**Definition:**
`std::weak_ptr` is a smart pointer that holds a non-owning reference to an object managed by `shared_ptr`. It is used to break circular references.

**Example:**

```cpp
#include <iostream>
#include <memory>
using namespace std;

class B; // Forward declaration

class A {
public:
    shared_ptr<B> b;
    ~A() { cout << "A destroyed" << endl; }
};

class B {
public:
    weak_ptr<A> a; // Prevent circular reference
    ~B() { cout << "B destroyed" << endl; }
};

int main() {
    shared_ptr<A> a = make_shared<A>();
    a->b = make_shared<B>();
    a->b->a = a; // No strong ownership
}
```

---

## 2. Exception Handling

### 2.1 Try, Catch, and Throw

**Definition:**
C++ provides a way to handle errors through exceptions. You can throw exceptions and catch them using `try` and `catch` blocks.

**Example:**

```cpp
#include <iostream>
using namespace std;

void divide(int a, int b) {
    if (b == 0) {
        throw runtime_error("Division by zero");
    }
    cout << "Result: " << a / b << endl;
}

int main() {
    try {
        divide(10, 0);
    } catch (const runtime_error& e) {
        cout << "Error: " << e.what() << endl; // Output: Error: Division by zero
    }
}
```

### 2.2 Custom Exceptions

**Definition:**
You can define your own exception classes by inheriting from `std::exception`.

**Example:**

```cpp
#include <iostream>
#include <exception>
using namespace std;

class MyException : public exception {
public:
    const char* what() const noexcept override {
        return "My custom exception occurred";
    }
};

int main() {
    try {
        throw MyException();
    } catch (const MyException& e) {
        cout << e.what() << endl; // Output: My custom exception occurred
    }
}
```

---

## 3. File I/O Operations

### 3.1 Reading from Files

**Definition:**
C++ provides file streams to perform input and output operations on files using `fstream`, `ifstream`, and `ofstream`.

**Example:**

```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main() {
    ifstream inFile("example.txt");
    string line;

    while (getline(inFile, line)) {
        cout << line << endl;
    }
    inFile.close();
}
```

### 3.2 Writing to Files

**Definition:**
Use `ofstream` to write data to files.

**Example:**

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ofstream outFile("output.txt");
    outFile << "Hello, File I/O!" << endl;
    outFile.close();
}
```

### 3.3 File Streams

**Definition:**
`fstream` can be used for both reading and writing.

**Example:**

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    fstream file("example.txt", ios::in | ios::out | ios::app);
    if (!file) {
        cout << "File not found!" << endl;
        return 1;
    }
    file << "Appending new line." << endl;
    file.close();
}
```

---

## 4. Practical Exercises

### Exercise 1: Smart Pointer Implementation

**Task:** Create a simple class that uses `shared_ptr` to manage dynamic memory for a list of integers.

**Solution:**

```cpp
#include <iostream>
#include <memory>
#include <vector>
using namespace std;

class IntList {
private:
    vector<shared_ptr<int>> list;

public:
    void add(int value) {
        list.push_back(make_shared<int>(value));
    }

    void display() const {
        for (const auto& item : list) {
            cout << *item << " ";
        }
        cout << endl;
    }
};

int main() {
    IntList myList;
    myList.add(10);
    myList.add(20);
    myList.display(); // Output: 10 20
}
```

### Exercise 2: Exception Handling Scenarios

**Task:** Write a function that takes an integer and throws an exception if it’s negative.

**Solution:**

```cpp
#include <iostream>
#include <exception>
using namespace std;

void checkPositive(int number) {
    if (number < 0) {
        throw invalid_argument("Negative number not allowed");
    }
}

int main() {
    try {
        checkPositive(-5);
    } catch (const invalid_argument& e) {
        cout << "Error: " << e.what() << endl; // Output: Error: Negative number not allowed
    }
}
```

### Exercise 3: File I/O Tasks

**Task:** Write a program to read numbers from a file and calculate their sum.

**Solution:**

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ifstream inFile("numbers.txt");
    int number;
    int sum = 0;

    while (inFile >> number) {
        sum += number;
    }
    inFile.close();
    cout << "Sum: " << sum << endl;
}
```

---

## 5. Further Learning Resources

### Books
- **“C++ Concurrency in Action” by Anthony Williams:** For understanding multithreading and concurrency in C++.
- **“Effective Modern C++” by Scott Meyers:** Focuses on best practices in modern C++ (C++11 and beyond).

### Online Courses
- **Pluralsight:** Offers in-depth C++ courses covering intermediate and advanced topics.
- **Codecademy:** Interactive learning platform for programming languages including C++.

### Documentation
- **cplusplus.com:** A comprehensive reference for C++ programming language features and libraries.

---

### Conclusion

By the end of Day 6, you should have a strong grasp of smart pointers, exception handling, and file I/O operations in C++. Continue to practice these concepts with more advanced projects or challenges to solidify your understanding and enhance your C++ skills. If you need further details on specific topics or additional exercises, let me know!