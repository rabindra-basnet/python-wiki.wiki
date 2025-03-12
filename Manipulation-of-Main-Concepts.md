I'll cover **dictionaries, lists, tuples, and sets** from **basics to advanced**, including **loops and conditions**, along with **real-world use cases**.  

---

# **1️⃣ Lists (`list`)**
A **list** is an **ordered**, **mutable** (changeable) collection of items.

### **✅ Basic List Operations**
```python
fruits = ["apple", "banana", "cherry"]
print(fruits[0])  # Output: apple
print(fruits[-1])  # Output: cherry
```
👉 **Lists allow duplicate values and are indexed**.  

---

### **✅ Looping Over a List**
```python
for fruit in fruits:
    print(fruit)
```
**Use case**: Useful for processing multiple items in a collection.  

---

### **✅ Adding & Removing Elements**
```python
fruits.append("orange")  # Add to end
fruits.insert(1, "grape")  # Add at index 1
fruits.remove("banana")  # Remove a specific item
print(fruits)
```
**Use case**: Adding new data dynamically, like a shopping cart.

---

### **✅ List Comprehension (Advanced)**
```python
numbers = [1, 2, 3, 4, 5]
squares = [num**2 for num in numbers if num % 2 == 0]
print(squares)  # Output: [4, 16]
```
**Use case**: Quickly filtering or transforming data.  

---

---

# **2️⃣ Tuples (`tuple`)**
A **tuple** is an **ordered**, **immutable** (unchangeable) collection.

### **✅ Tuple Basics**
```python
coordinates = (10, 20)
print(coordinates[0])  # Output: 10
```
👉 **Use case**: When you don’t want data to change, e.g., storing fixed coordinates.

---

### **✅ Tuple Unpacking**
```python
x, y = coordinates
print(x)  # Output: 10
print(y)  # Output: 20
```
**Use case**: Assigning multiple values at once.

---

### **✅ Looping Through a Tuple**
```python
for value in coordinates:
    print(value)
```
👉 **Tuples are faster than lists and use less memory**.

---

---

# **3️⃣ Sets (`set`)**
A **set** is an **unordered**, **unique** collection.

### **✅ Set Basics**
```python
unique_numbers = {1, 2, 3, 3, 2, 1}
print(unique_numbers)  # Output: {1, 2, 3}
```
👉 **Use case**: Removing duplicates from data.

---

### **✅ Adding & Removing Elements**
```python
unique_numbers.add(4)
unique_numbers.remove(1)
print(unique_numbers)  # Output: {2, 3, 4}
```
**Use case**: Tracking unique user IDs.

---

### **✅ Set Operations**
```python
A = {1, 2, 3}
B = {3, 4, 5}

print(A | B)  # Union → {1, 2, 3, 4, 5}
print(A & B)  # Intersection → {3}
print(A - B)  # Difference → {1, 2}
```
**Use case**: Finding common elements between groups.

---

---

# **4️⃣ Dictionaries (`dict`)**
A **dictionary** stores **key-value pairs**.

### **✅ Dictionary Basics**
```python
student = {"name": "Alice", "age": 20}
print(student["name"])  # Output: Alice
```
👉 **Use case**: Storing structured data.

---

### **✅ Looping Through a Dictionary**
```python
for key, value in student.items():
    print(f"{key}: {value}")
```
**Use case**: Extracting data efficiently.

---

### **✅ Adding & Removing Elements**
```python
student["grade"] = "A"
del student["age"]
print(student)  # Output: {'name': 'Alice', 'grade': 'A'}
```
**Use case**: Updating user profiles dynamically.

---

### **✅ Dictionary Comprehension (Advanced)**
```python
numbers = [1, 2, 3, 4]
squares_dict = {num: num**2 for num in numbers}
print(squares_dict)  # Output: {1: 1, 2: 4, 3: 9, 4: 16}
```
**Use case**: Fast data transformation.

---

# **🎯 Final Practice Challenge**
Try combining **lists, sets, tuples, and dictionaries** in a small project:

👉 **Task**: Create a program that tracks students' test scores and finds:  
✅ The highest score  
✅ The lowest score  
✅ The unique subjects they studied  
