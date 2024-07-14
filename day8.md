# C++ Beginner to Advanced Series: Day 8

**Day 8: Templates and the Standard Template Library (STL)**

## Table of Contents

1. **Introduction to Templates**
   - What are Templates?
   - Benefits of Using Templates
   - Function Templates
   - Class Templates

2. **Introduction to the Standard Template Library (STL)**
   - What is STL?
   - Components of STL
   - Benefits of Using STL

3. **Containers in STL**
   - Sequence Containers
     - `vector`
     - `list`
     - `deque`
   - Associative Containers
     - `set`
     - `map`
   - Unordered Associative Containers
     - `unordered_set`
     - `unordered_map`

4. **Iterators in STL**
   - What are Iterators?
   - Types of Iterators
   - Using Iterators with Containers

5. **Algorithms in STL**
   - Introduction to STL Algorithms
   - Commonly Used Algorithms
   - Using Algorithms with Containers

6. **Practical Example: Building a Simple Inventory System**
   - Requirements
   - Designing Classes with Templates
   - Implementation
   - Conclusion

7. **Conclusion and What’s Next?**

---

## 1. Introduction to Templates

### What are Templates?

Templates are a powerful feature in C++ that allow you to write generic and reusable code. They enable you to create functions and classes that can operate with any data type without sacrificing type safety.

### Benefits of Using Templates

- **Code Reusability:** Write a single function or class definition that works with any data type.
- **Type Safety:** Templates provide type checking at compile time, reducing runtime errors.
- **Maintainability:** Easier to manage and extend codebases when using generic programming.

### Function Templates

A function template defines a family of functions that can operate on different data types.

```cpp
template <typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    cout << add(5, 10) << endl;           // Outputs 15
    cout << add(5.5, 2.5) << endl;       // Outputs 8.0
    return 0;
}
```

### Class Templates

Class templates allow you to create classes that can handle any data type.

```cpp
template <typename T>
class Box {
private:
    T value;
public:
    Box(T v) : value(v) {}
    T getValue() {
        return value;
    }
};

int main() {
    Box<int> intBox(123);
    Box<string> strBox("Hello");
    
    cout << intBox.getValue() << endl;   // Outputs 123
    cout << strBox.getValue() << endl;    // Outputs Hello
    return 0;
}
```

---

## 2. Introduction to the Standard Template Library (STL)

### What is STL?

The Standard Template Library (STL) is a powerful set of C++ template classes that provide general-purpose classes and functions with templates. It is a collection of algorithms and data structures.

### Components of STL

STL consists of four main components:

1. **Algorithms:** Functions that operate on data structures (like sorting, searching, etc.).
2. **Containers:** Data structures to hold collections of data (like vectors, lists, sets, etc.).
3. **Iterators:** Objects that provide a way to access elements of a container sequentially.
4. **Functors:** Objects that can be called as if they are functions.

### Benefits of Using STL

- **Efficiency:** STL is implemented with efficiency in mind.
- **Generality:** Provides generic data structures and algorithms that can work with any data type.
- **Ease of Use:** Built-in implementations reduce development time and complexity.

---

## 3. Containers in STL

### Sequence Containers

Sequence containers store elements in a linear sequence. The main sequence containers are:

#### `vector`

A dynamic array that can grow in size. It allows random access and efficient insertion/deletion at the end.

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> numbers = {1, 2, 3};
    numbers.push_back(4);
    
    for (int num : numbers) {
        cout << num << " "; // Outputs: 1 2 3 4
    }
    
    return 0;
}
```

#### `list`

A doubly linked list that allows efficient insertion and deletion of elements.

```cpp
#include <iostream>
#include <list>
using namespace std;

int main() {
    list<int> myList = {1, 2, 3};
    myList.push_back(4);
    
    for (int num : myList) {
        cout << num << " "; // Outputs: 1 2 3 4
    }
    
    return 0;
}
```

#### `deque`

A double-ended queue that allows insertion and deletion at both ends.

```cpp
#include <iostream>
#include <deque>
using namespace std;

int main() {
    deque<int> myDeque = {1, 2, 3};
    myDeque.push_front(0);
    
    for (int num : myDeque) {
        cout << num << " "; // Outputs: 0 1 2 3
    }
    
    return 0;
}
```

### Associative Containers

Associative containers store elements in a specific order, allowing fast retrieval based on keys.

#### `set`

A collection of unique elements, automatically sorted.

```cpp
#include <iostream>
#include <set>
using namespace std;

int main() {
    set<int> mySet = {2, 3, 1};
    
    mySet.insert(4);
    
    for (int num : mySet) {
        cout << num << " "; // Outputs: 1 2 3 4
    }
    
    return 0;
}
```

#### `map`

A collection of key-value pairs where keys are unique.

```cpp
#include <iostream>
#include <map>
using namespace std;

int main() {
    map<string, int> ageMap;
    ageMap["Alice"] = 30;
    ageMap["Bob"] = 25;

    for (auto& pair : ageMap) {
        cout << pair.first << ": " << pair.second << endl;
    }
    
    return 0;
}
```

### Unordered Associative Containers

These containers provide faster access for unordered elements.

#### `unordered_set`

A collection of unique elements without any specific order.

```cpp
#include <iostream>
#include <unordered_set>
using namespace std;

int main() {
    unordered_set<int> myUnorderedSet = {2, 3, 1};
    myUnorderedSet.insert(4);
    
    for (int num : myUnorderedSet) {
        cout << num << " "; // Output may vary in order
    }
    
    return 0;
}
```

#### `unordered_map`

A collection of key-value pairs without a specific order.

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

int main() {
    unordered_map<string, int> ageMap;
    ageMap["Alice"] = 30;
    ageMap["Bob"] = 25;

    for (auto& pair : ageMap) {
        cout << pair.first << ": " << pair.second << endl; // Output order may vary
    }
    
    return 0;
}
```

---

## 4. Iterators in STL

### What are Iterators?

Iterators are objects that allow you to traverse the elements of a container without exposing the underlying structure of the container.

### Types of Iterators

1. **Input Iterators:** Can read data from the container.
2. **Output Iterators:** Can write data to the container.
3. **Forward Iterators:** Can read/write data in a single pass.
4. **Bidirectional Iterators:** Can traverse both forward and backward.
5. **Random Access Iterators:** Can access any element in constant time.

### Using Iterators with Containers

Using iterators to traverse a `vector`:

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> numbers = {1, 2, 3, 4};
    vector<int>::iterator it;

    for (it = numbers.begin(); it != numbers.end(); ++it) {
        cout << *it << " "; // Outputs: 1 2 3 4
    }
    
    return 0;
}
```

---

## 5. Algorithms in STL

### Introduction to STL Algorithms

STL provides a rich set of algorithms that can be applied to STL containers. These algorithms work seamlessly with iterators.

### Commonly Used Algorithms

1. **Sort:**

```cpp
#include <algorithm>
#include <vector>
#include <iostream>
using namespace std;

int main() {
    vector<int> numbers = {4, 2, 3, 1};
    sort(numbers.begin(), numbers.end());

    for (int num : numbers) {
        cout << num << " "; // Outputs: 1 2 3 4
    }
    
    return 0;
}
```

2. **Find:**

```cpp
#include <algorithm>
#include <vector>
#include <iostream>
using namespace std;

int main() {
    vector<int> numbers = {1, 2, 3, 4};
    auto it = find(numbers.begin(), numbers.end(), 3);
    
    if (it != numbers.end()) {
        cout << "Found: " << *it << endl; // Outputs: Found: 3
    }
    
    return 0;
}


```

3. **Count:**

```cpp
#include <algorithm>
#include <vector>
#include <iostream>
using namespace std;

int main() {
    vector<int> numbers = {1, 2, 3, 1, 4};
    int count = std::count(numbers.begin(), numbers.end(), 1);
    
    cout << "Count of 1: " << count << endl; // Outputs: Count of 1: 2
    
    return 0;
}
```

### Using Algorithms with Containers

Combining containers and algorithms:

```cpp
#include <algorithm>
#include <vector>
#include <iostream>
using namespace std;

int main() {
    vector<int> numbers = {4, 1, 3, 2};
    sort(numbers.begin(), numbers.end());

    for (int num : numbers) {
        cout << num << " "; // Outputs: 1 2 3 4
    }
    
    return 0;
}
```

---

## 6. Practical Example: Building a Simple Inventory System

### Requirements

We will create a simple inventory system that can manage items in a store. The system will allow adding new items, viewing all items, and searching for an item.

### Designing Classes with Templates

1. **Item Class:**
   - Attributes: name, quantity, price
   - Methods: displayDetails

2. **Inventory Class:**
   - Attributes: list of items (using `vector<Item>`)
   - Methods: addItem, displayItems, findItem

### Implementation

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

template <typename T>
class Item {
private:
    string name;
    T quantity;
    double price;

public:
    Item(string n, T q, double p) : name(n), quantity(q), price(p) {}

    void displayDetails() {
        cout << "Item: " << name << ", Quantity: " << quantity << ", Price: $" << price << endl;
    }

    string getName() {
        return name;
    }
};

template <typename T>
class Inventory {
private:
    vector<Item<T>> items;

public:
    void addItem(Item<T> item) {
        items.push_back(item);
    }

    void displayItems() {
        for (auto& item : items) {
            item.displayDetails();
        }
    }

    Item<T>* findItem(string name) {
        auto it = find_if(items.begin(), items.end(), [&](Item<T>& item) {
            return item.getName() == name;
        });
        
        return it != items.end() ? &(*it) : nullptr;
    }
};

int main() {
    Inventory<int> inventory;

    inventory.addItem(Item<int>("Apple", 50, 0.5));
    inventory.addItem(Item<int>("Banana", 30, 0.25));

    cout << "Inventory Items:" << endl;
    inventory.displayItems();

    string searchItem = "Apple";
    Item<int>* foundItem = inventory.findItem(searchItem);
    if (foundItem) {
        cout << searchItem << " found in inventory." << endl;
    } else {
        cout << searchItem << " not found in inventory." << endl;
    }

    return 0;
}
```

---

## 7. Conclusion and What’s Next?

In this session, we explored **Templates** and the **Standard Template Library (STL)** in C++. We learned about various types of templates, containers, iterators, and algorithms provided by STL. Understanding these concepts is crucial for writing efficient and reusable C++ code.

### What’s Next?

In the next session, we will delve into **Exception Handling** in C++, where we will learn how to manage errors gracefully in our applications.

---

Feel free to ask if you need more details on any specific section or examples!