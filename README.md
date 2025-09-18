# Generalized Data Structures Library

## Overview

The **Generalized Data Structures Library** is a **C++ template-based library** that provides implementations of common data structures and algorithms.
Authored by **Shreyas Prakash Thorat**, this library supports **generic programming**, allowing users to work with various data types.

It includes data structures such as **queues, stacks, linked lists (singly & doubly, linear & circular), binary search trees, and arrays**, along with **sorting and searching algorithms**.

The project is designed for **educational purposes**, demonstrating the implementation of fundamental data structures and algorithms in C++.

---

## ✨ Features

* **Generic Implementation**: Uses C++ templates to support any data type.
* **Data Structures**:

  * Queue 
  * Stack
  * Singly Linear Linked List
  * Doubly Linear Linked List 
  * Singly Circular Linked List
  * Doubly Circular Linked List 
  * Binary Search Tree 
  * Array-based Sorting 
  * Array-based Searching
  * Specialized Linked Lists
* **Algorithms**:

  * **Sorting**: Bubble Sort, Optimized Bubble Sort, Selection Sort, Insertion Sort
  * **Searching**: Linear Search, Bidirectional Search, Binary Search (for increasing & decreasing sorted arrays)
* **Linked List Operations**: Insertion, Deletion, Display, Count, Occurrences, Sum of Digits, Palindrome Checks
* **BST Operations**: Inorder, Preorder, Postorder traversals, Search, Leaf/Parent node count
* **Memory Management**: Includes destructors for proper deallocation of memory
* **Documentation**: Every class & function includes a header with:

  ```cpp
  ///////////////////////////////////////////////////////////////////////
  // Function Name: <FunctionName>
  // Description  : <Brief description>
  // Input        : <Parameters>
  // Output       : <Return or effect>
  // Author       : <Name of Author>
  ///////////////////////////////////////////////////////////////////////
  ```

---

## 📂 Project Structure

**File**: `Generalised_DataStructure_library.cpp`
Contains all class definitions, implementations, and a `main()` function for testing.

### Classes Implemented

* `QueueX<T>` – Generic queue
* `StackX<T>` – Generic stack
* `SinglyCLL<T>` – Singly circular linked list
* `DoublyCLL<T>` – Doubly circular linked list
* `SinglyLL<T>` – Singly linear linked list
* `DoublyLL<T>` – Doubly linear linked list (with destructor)
* `BST<T>` – Binary search tree with traversal & node count
* `ArrayX<T>` – Array with sorting algorithms
* `ArrayXSearch<T>` – Array with searching algorithms
* `SinglyLL_34<T>` – Specialized singly linked list (first/last occurrence, max, min, addition)
* `SinglyLL_35<T>` – Specialized singly linked list (even/odd count, digit operations, palindrome checks)
* `SinglyLL_36<T>` – Specialized singly linked list (product of digits, sum, prime & perfect checks, factors)

---

## ⚙️ Requirements

* **Compiler**: C++11 or later (`g++`, `clang++`)
* **Standard Library**: `<iostream>`
* **OS**: Platform-independent (Windows, Linux, macOS)

---

## 🚀 Installation & Compilation

Clone or download the repository and compile:

```bash
g++ -o GeneralizedDataStructures Generalised_DataStructure_library.cpp
```

Run:

```bash
./GeneralizedDataStructures
```

---

## 🖥️ Usage Example

```cpp
#include "Generalised_DataStructure_library.cpp"

int main() {
    // Example with Queue
    QueueX<int> queue;
    queue.Enqueue(10);
    queue.Enqueue(20);
    queue.Display(); 
    cout << "Count: " << queue.Count() << endl;

    // Example with BST
    BST<int> bst;
    bst.Insert(50);
    bst.Insert(30);
    bst.Insert(70);
    bst.Inorder(); 
    cout << "Leaf Nodes: " << bst.CountLeafNodes() << endl;

    // Example with Array Sorting
    ArrayX<int> arr(5);
    arr.Accept(); // Input elements
    arr.BubbleSort();
    arr.Display();

    return 0;
}
```

---

## 📊 Example Output

```
Inside Main
Elements of Queue are :
 | 11 | -  | 21 | -  | 51 | -  | 101 |
Removed Element is : 11
 | 21 | -  | 51 | -  | 101 |
Number of Elements in Queue are : 3

Elements of Stack are :
 | 101 |
 | 51 |
 | 21 |
 | 11 |
Removed Element is : 101

Inorder Traversal :
11    21    51    75    101
Number of Leaf Nodes are : 2
Number of Parent Nodes are : 3
```

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Add new data structures, optimize algorithms, or fix bugs
3. Follow the documentation format for function headers
4. Submit a pull request with a description of your changes

---

## 👤 Author

**Name**: Shreyas Prakash Thorat


---


