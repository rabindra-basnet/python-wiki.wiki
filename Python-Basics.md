**Python Week 1 Learning Plan**

## **Day 1-2: Python Basics**
### **Concepts to Cover:**
- **Installing Python and Setting Up the Environment**: Install Python from [[python.org](https://www.python.org/)](https://www.python.org/), set up VS Code/PyCharm, and configure the terminal.
- **Understanding the Python Interpreter and Script Execution**: Learn how to run Python in interactive mode (`python` in terminal) and execute scripts (`python script.py`).
- **Variables and Data Types**: Python supports `int`, `float`, `str`, `bool`, and more.
  ```python
  age = 25  # Integer
  height = 5.9  # Float
  name = "Alice"  # String
  is_student = True  # Boolean
  ```
- **Basic I/O Operations**: Get user input and display output.
  ```python
  name = input("Enter your name: ")
  print(f"Hello, {name}!")
  ```
- **Operators**: Arithmetic (`+`, `-`, `*`, `/`), comparison (`==`, `!=`, `>`, `<`), logical (`and`, `or`, `not`).
- **Conditional Statements**: Control flow using `if-elif-else`.
  ```python
  age = int(input("Enter your age: "))
  if age >= 18:
      print("You are an adult.")
  else:
      print("You are a minor.")
  ```
- **Loops**: Repeating tasks with `for` and `while`.
  ```python
  for i in range(5):
      print(f"Iteration {i}")
  ```

### **Why These Concepts Matter:**
Understanding these basics is crucial because every program, whether simple or complex, relies on them. Without them, you cannot build logic in Python.

### **Production-Level Tip:**
Use `f-strings` for clean and readable output formatting.
```python
name = "Alice"
age = 25
print(f"Hello, my name is {name} and I am {age} years old.")
```

---

## **Day 3: Functions & Data Structures**
### **Concepts to Cover:**
- **Defining Functions**: Functions help reuse code and keep it organized.
  ```python
  def greet(name):
      return f"Hello, {name}!"
  print(greet("Alice"))
  ```
- **Function Arguments & Return Values**:
  ```python
  def add(a, b):
      return a + b
  result = add(5, 3)
  print(result)
  ```
- **Lists**: Ordered, mutable collections.
  ```python
  fruits = ["Apple", "Banana", "Cherry"]
  print(fruits[0])  # Accessing elements
  ```
- **Tuples**: Immutable collections.
  ```python
  coordinates = (10, 20)
  ```
- **Dictionaries**: Key-value pairs.
  ```python
  student = {"name": "Alice", "age": 20}
  print(student["name"])  
  ```
- **List Comprehensions**: Efficient data transformations.
  ```python
  squares = [x**2 for x in range(5)]
  ```

### **Production-Level Tip:**
Use dictionary comprehensions for optimized data transformation.
```python
students = ["Alice", "Bob", "Charlie"]
grade_map = {student: "Not Graded" for student in students}
print(grade_map)
```

---

## **Day 4: Object-Oriented Programming (OOP)**
### **Concepts to Cover:**
- **Classes & Objects**: OOP organizes code better.
  ```python
  class Car:
      def __init__(self, brand, model):
          self.brand = brand
          self.model = model
  car = Car("Toyota", "Camry")
  print(car.brand)
  ```
- **Encapsulation**: Keeping data secure.
  ```python
  class BankAccount:
      def __init__(self, balance):
          self.__balance = balance
  ```

### **Why These Concepts Matter:**
OOP allows code reuse and better structuring, especially for large applications.

### **Production-Level Tip:**
Encapsulation keeps data safe from unintended modifications.

---

## **Day 5: File Handling & Error Handling**
### **Concepts to Cover:**
- **Reading/Writing Files**:
  ```python
  with open("data.txt", "r") as file:
      content = file.read()
  ```
- **Exception Handling**:
  ```python
  try:
      x = 5 / 0
  except ZeroDivisionError:
      print("Cannot divide by zero!")
  ```

### **Why These Concepts Matter:**
File handling is crucial for working with stored data.

---

## **Day 6: Modules, Libraries, and Virtual Environments**
### **Concepts to Cover:**
- **Using Modules**:
  ```python
  import math
  print(math.sqrt(16))
  ```
- **Installing Packages**:
  ```sh
  pip install requests
  ```
- **Using Virtual Environments**:
  ```sh
  python -m venv myenv
  ```

### **Why These Concepts Matter:**
Modules improve code organization and avoid redundancy.

---

## **Day 7: Mini Project & Code Refactoring**
### **Project:**
Build a **To-Do List Application** that allows users to:
- Add, remove, and display tasks
- Save tasks to a file

### **Concepts to Cover:**
- Applying all learned concepts
- Writing clean, maintainable code
- Understanding refactoring techniques

### **Why Refactoring Matters:**
Refactoring enhances readability, efficiency, and maintainability.

### **Production-Level Tip:**
Use functions to modularize code.
```python
class TodoList:
    def __init__(self):
        self.tasks = []

    def add_task(self, task):
        self.tasks.append(task)

    def remove_task(self, task):
        if task in self.tasks:
            self.tasks.remove(task)

    def show_tasks(self):
        for idx, task in enumerate(self.tasks, 1):
            print(f"{idx}. {task}")

# Usage
todo = TodoList()
todo.add_task("Learn Python")
todo.add_task("Write Code")
todo.show_tasks()
todo.remove_task("Learn Python")
todo.show_tasks()

```

By the end of Week 1, students will be confident in Python basics, best practices, and production-level coding techniques.
You're absolutely right—many beginners struggle with logic because they don't fully grasp how to manipulate **functions**, **data structures**, and **loops** together. Let’s break it down and develop a **step-by-step approach** to improving logic-building skills.

---

### **Why Beginners Struggle with Logic**
1. **Lack of Decomposition** – They don’t break problems into smaller steps.
2. **Forgetting Data Flow** – They don’t track how data moves through a program.
3. **Not Practicing Enough with Patterns** – They don’t recognize common programming patterns.
4. **Skipping Dry Runs** – They don’t test their logic with pen and paper or print statements.

---

## **Step-by-Step Approach to Mastering Logic**
We’ll use **loops**, **lists**, and **functions** together to reinforce logical thinking.

### **Step 1: Understanding Data Manipulation**
First, practice accessing, modifying, and iterating over data structures.

#### **Example 1: Extract Even Numbers from a List**
```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
even_numbers = [num for num in numbers if num % 2 == 0]
print(even_numbers)  # Output: [2, 4, 6, 8, 10]
```
👉 **What’s happening here?**
- We loop through `numbers` using list comprehension.
- The condition `num % 2 == 0` filters even numbers.
- The result is stored in a new list.

#### **Exercise: Can you modify this code to find odd numbers?**

---

### **Step 2: Writing Functions for Reusability**
#### **Example 2: Create a Function to Count Words in a Sentence**
```python
def count_words(sentence):
    words = sentence.split()
    return len(words)

print(count_words("Python is awesome!"))  # Output: 3
```
👉 **What’s happening here?**
- We use `.split()` to break the sentence into words.
- We return the length of the resulting list.

#### **Exercise: Modify this function to return both the word count and the longest word.**

---

### **Step 3: Combining Functions and Loops**
#### **Example 3: Find the Longest Word in a List**
```python
def find_longest_word(words):
    longest = ""
    for word in words:
        if len(word) > len(longest):
            longest = word
    return longest

word_list = ["apple", "banana", "cherry", "blueberry"]
print(find_longest_word(word_list))  # Output: blueberry
```
👉 **What’s happening here?**
- We iterate over the `word_list` to check each word’s length.
- If the current word is longer than `longest`, we update it.

#### **Exercise: Modify this function to return both the longest and shortest words.**

---

### **Step 4: Applying Logic in Real Problems**
#### **Example 4: Creating a To-Do List Manager**
```python
class TodoList:
    def __init__(self):
        self.tasks = []

    def add_task(self, task):
        self.tasks.append(task)

    def remove_task(self, task):
        if task in self.tasks:
            self.tasks.remove(task)

    def show_tasks(self):
        for idx, task in enumerate(self.tasks, 1):
            print(f"{idx}. {task}")

# Usage
todo = TodoList()
todo.add_task("Learn Python")
todo.add_task("Write Code")
todo.show_tasks()
todo.remove_task("Learn Python")
todo.show_tasks()
```
👉 **What’s happening here?**
- We created a class to manage tasks.
- `add_task()` adds a task, `remove_task()` deletes it, `show_tasks()` lists them.

#### **Exercise: Modify this program to allow marking tasks as “completed.”**

---

## **Final Tip: Always Dry Run Your Code**
1. **Write down sample inputs.**
2. **Go through each loop iteration manually.**
3. **Track how values change in variables.**
4. **Use `print()` statements if confused.**

Would you like more practice exercises or real-world logic problems to solve? 🚀