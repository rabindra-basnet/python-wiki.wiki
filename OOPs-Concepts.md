<html>
<body>
<!--StartFragment--><html><head></head><body><h1><strong>Object-Oriented Programming (OOP) in Python</strong></h1>
<p>OOP (Object-Oriented Programming) is a <strong>programming paradigm</strong> that helps structure and organize code efficiently. It is <strong>widely used</strong> in <strong>real-world applications</strong> because it models things as <strong>objects</strong> with attributes (data) and behaviors (functions/methods).</p>
<hr>
<h2><strong>🔹 Why Use OOP?</strong></h2>
<p>✅ <strong>Encapsulation</strong>: Hides unnecessary details and protects data.<br>
✅ <strong>Reusability</strong>: Avoids repetition by reusing code (inheritance).<br>
✅ <strong>Modularity</strong>: Code is <strong>organized</strong> into reusable objects.<br>
✅ <strong>Scalability</strong>: Helps in managing large projects efficiently.<br>
✅ <strong>Real-World Representation</strong>: Models real-world entities like users, products, cars, etc.</p>
<hr>
<h1><strong>1️⃣ OOP Concepts with Real-World Examples</strong></h1>
<h2><strong>1. Classes and Objects</strong></h2>
<ul>
<li><strong>Class</strong> = Blueprint (like a car model).</li>
<li><strong>Object</strong> = Instance of a class (a specific car).</li>
</ul>
<h3><strong>📝 Example: Defining a <code inline="">Car</code> Class</strong></h3>
<pre><code class="language-python">class Car:
    def __init__(self, brand: str, model: str, year: int):  
        self.brand = brand  # Attribute
        self.model = model
        self.year = year

    def display_info(self) -&gt; str:
        return f"{self.year} {self.brand} {self.model}"

# Creating objects (instances)
car1 = Car("Toyota", "Camry", 2022)
car2 = Car("Tesla", "Model S", 2023)

print(car1.display_info())  # Output: 2022 Toyota Camry
print(car2.display_info())  # Output: 2023 Tesla Model S
</code></pre>
<p>✅ <strong>Why use classes?</strong></p>
<ul>
<li>Groups related data and behavior together.</li>
<li>Allows easy <strong>instantiation</strong> (creating multiple cars).</li>
</ul>
<hr>
<h2><strong>2. Encapsulation (Data Hiding)</strong></h2>
<p>Encapsulation protects <strong>data from direct access</strong> by making attributes <strong>private</strong>.</p>
<h3><strong>📝 Example: Bank Account with Encapsulation</strong></h3>
<pre><code class="language-python">class BankAccount:
    def __init__(self, owner: str, balance: float):
        self.owner = owner
        self.__balance = balance  # Private attribute

    def deposit(self, amount: float) -&gt; None:
        if amount &gt; 0:
            self.__balance += amount
            print(f"${amount} deposited. New Balance: ${self.__balance}")
    
    def withdraw(self, amount: float) -&gt; None:
        if amount &lt;= self.__balance:
            self.__balance -= amount
            print(f"${amount} withdrawn. Remaining Balance: ${self.__balance}")
        else:
            print("Insufficient balance!")

    def get_balance(self) -&gt; float:
        return self.__balance

# Creating an account
account = BankAccount("Alice", 1000)

account.deposit(500)  # Output: $500 deposited. New Balance: $1500
account.withdraw(2000)  # Output: Insufficient balance!
</code></pre>
<p>✅ <strong>Why use encapsulation?</strong></p>
<ul>
<li>Prevents direct access to sensitive data (<code inline="">__balance</code>).</li>
<li>Provides <strong>controlled access</strong> using methods (<code inline="">deposit</code>, <code inline="">withdraw</code>).</li>
</ul>
<hr>
<h2><strong>3. Inheritance (Code Reusability)</strong></h2>
<p>Inheritance allows a <strong>child class</strong> to inherit attributes and methods from a <strong>parent class</strong>.</p>
<h3><strong>📝 Example: Vehicle Inheriting from a Parent Class</strong></h3>
<pre><code class="language-python">class Vehicle:
    def __init__(self, brand: str, speed: int):
        self.brand = brand
        self.speed = speed

    def move(self) -&gt; str:
        return f"{self.brand} is moving at {self.speed} km/h."

# Car class inherits from Vehicle
class Car(Vehicle):
    def __init__(self, brand: str, speed: int, fuel: str):
        super().__init__(brand, speed)  # Calling parent constructor
        self.fuel = fuel

    def refuel(self) -&gt; str:
        return f"{self.brand} is refueled with {self.fuel}."

# Bike class inherits from Vehicle
class Bike(Vehicle):
    def __init__(self, brand: str, speed: int, helmet: bool):
        super().__init__(brand, speed)
        self.helmet = helmet

car = Car("Toyota", 120, "Petrol")
bike = Bike("Harley Davidson", 80, True)

print(car.move())  # Output: Toyota is moving at 120 km/h.
print(car.refuel())  # Output: Toyota is refueled with Petrol.
print(bike.move())  # Output: Harley Davidson is moving at 80 km/h.
</code></pre>
<p>✅ <strong>Why use inheritance?</strong></p>
<ul>
<li><strong>Avoids redundancy</strong>: <code inline="">Car</code> and <code inline="">Bike</code> reuse <code inline="">Vehicle</code> functionality.</li>
<li><strong>Extends functionality</strong> without modifying the parent class.</li>
</ul>
<hr>
<h2><strong>4. Polymorphism (Different Behaviors for Different Objects)</strong></h2>
<p>Polymorphism allows <strong>methods with the same name</strong> to behave <strong>differently</strong> in different classes.</p>
<h3><strong>📝 Example: Animals Making Different Sounds</strong></h3>
<pre><code class="language-python">class Animal:
    def make_sound(self) -&gt; str:
        return "Some generic animal sound."

class Dog(Animal):
    def make_sound(self) -&gt; str:
        return "Bark!"

class Cat(Animal):
    def make_sound(self) -&gt; str:
        return "Meow!"

# Using polymorphism
animals = [Dog(), Cat(), Animal()]

for animal in animals:
    print(animal.make_sound())  
# Output:
# Bark!
# Meow!
# Some generic animal sound.
</code></pre>
<p>✅ <strong>Why use polymorphism?</strong></p>
<ul>
<li>Allows <strong>flexibility</strong> in method behavior.</li>
<li>Makes code <strong>scalable</strong> when adding new features.</li>
</ul>
<hr>
<h2><strong>5. Abstraction (Hiding Implementation Details)</strong></h2>
<p>Abstraction hides complex <strong>internal logic</strong> and provides a <strong>simpler interface</strong>.</p>
<h3><strong>📝 Example: Payment System</strong></h3>
<pre><code class="language-python">from abc import ABC, abstractmethod

class Payment(ABC):  # Abstract class
    @abstractmethod
    def process_payment(self, amount: float) -&gt; None:
        pass  # Method must be implemented by child classes

class CreditCardPayment(Payment):
    def process_payment(self, amount: float) -&gt; None:
        print(f"Processing credit card payment of ${amount}")

class PayPalPayment(Payment):
    def process_payment(self, amount: float) -&gt; None:
        print(f"Processing PayPal payment of ${amount}")

# Using abstraction
payment1 = CreditCardPayment()
payment1.process_payment(100)  # Output: Processing credit card payment of $100

payment2 = PayPalPayment()
payment2.process_payment(200)  # Output: Processing PayPal payment of $200
</code></pre>
<p>✅ <strong>Why use abstraction?</strong></p>
<ul>
<li><strong>Forces implementation</strong> in child classes.</li>
<li>Hides unnecessary complexity, exposing only <strong>essential</strong> functionality.</li>
</ul>
<hr>
<h1><strong>🚀 Where is OOP Used in the Real World?</strong></h1>

Industry | OOP Use Case
-- | --
Web Development | Django/Flask use OOP to manage users, authentication, and databases.
Game Development | Objects like Player, Enemy, Weapon in Pygame.
Finance & Banking | Account, Transaction, Loan classes in banking systems.
AI & Machine Learning | TensorFlow & PyTorch use objects for Model, Layer, Dataset.
E-commerce | Amazon uses Product, Cart, Order classes.


<hr>
<h1><strong>💡 Final Thoughts</strong></h1>
<p>OOP <strong>makes your code cleaner, reusable, and scalable</strong>. Whether you're building a <strong>web app, a banking system, or an AI model</strong>, OOP is a <strong>powerful</strong> way to structure your code.</p>
<p>Would you like to <strong>build a project using OOP</strong>? 🚀</p></body></html><!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment--><html><head></head><body><h1><strong>Object-Oriented Programming (OOP) in Python</strong></h1>
<p>OOP (Object-Oriented Programming) is a <strong>programming paradigm</strong> that helps structure and organize code efficiently. It is <strong>widely used</strong> in <strong>real-world applications</strong> because it models things as <strong>objects</strong> with attributes (data) and behaviors (functions/methods).</p>
<hr>
<h2><strong>🔹 Why Use OOP?</strong></h2>
<p>✅ <strong>Encapsulation</strong>: Hides unnecessary details and protects data.<br>
✅ <strong>Reusability</strong>: Avoids repetition by reusing code (inheritance).<br>
✅ <strong>Modularity</strong>: Code is <strong>organized</strong> into reusable objects.<br>
✅ <strong>Scalability</strong>: Helps in managing large projects efficiently.<br>
✅ <strong>Real-World Representation</strong>: Models real-world entities like users, products, cars, etc.</p>
<hr>
<h1><strong>1️⃣ OOP Concepts with Real-World Examples</strong></h1>
<h2><strong>1. Classes and Objects</strong></h2>
<ul>
<li><strong>Class</strong> = Blueprint (like a car model).</li>
<li><strong>Object</strong> = Instance of a class (a specific car).</li>
</ul>
<h3><strong>📝 Example: Defining a <code inline="">Car</code> Class</strong></h3>
<pre><code class="language-python">class Car:
    def __init__(self, brand: str, model: str, year: int):  
        self.brand = brand  # Attribute
        self.model = model
        self.year = year

    def display_info(self) -&gt; str:
        return f"{self.year} {self.brand} {self.model}"

# Creating objects (instances)
car1 = Car("Toyota", "Camry", 2022)
car2 = Car("Tesla", "Model S", 2023)

print(car1.display_info())  # Output: 2022 Toyota Camry
print(car2.display_info())  # Output: 2023 Tesla Model S
</code></pre>
<p>✅ <strong>Why use classes?</strong></p>
<ul>
<li>Groups related data and behavior together.</li>
<li>Allows easy <strong>instantiation</strong> (creating multiple cars).</li>
</ul>
<hr>
<h2><strong>2. Encapsulation (Data Hiding)</strong></h2>
<p>Encapsulation protects <strong>data from direct access</strong> by making attributes <strong>private</strong>.</p>
<h3><strong>📝 Example: Bank Account with Encapsulation</strong></h3>
<pre><code class="language-python">class BankAccount:
    def __init__(self, owner: str, balance: float):
        self.owner = owner
        self.__balance = balance  # Private attribute

    def deposit(self, amount: float) -&gt; None:
        if amount &gt; 0:
            self.__balance += amount
            print(f"${amount} deposited. New Balance: ${self.__balance}")
    
    def withdraw(self, amount: float) -&gt; None:
        if amount &lt;= self.__balance:
            self.__balance -= amount
            print(f"${amount} withdrawn. Remaining Balance: ${self.__balance}")
        else:
            print("Insufficient balance!")

    def get_balance(self) -&gt; float:
        return self.__balance

# Creating an account
account = BankAccount("Alice", 1000)

account.deposit(500)  # Output: $500 deposited. New Balance: $1500
account.withdraw(2000)  # Output: Insufficient balance!
</code></pre>
<p>✅ <strong>Why use encapsulation?</strong></p>
<ul>
<li>Prevents direct access to sensitive data (<code inline="">__balance</code>).</li>
<li>Provides <strong>controlled access</strong> using methods (<code inline="">deposit</code>, <code inline="">withdraw</code>).</li>
</ul>
<hr>
<h2><strong>3. Inheritance (Code Reusability)</strong></h2>
<p>Inheritance allows a <strong>child class</strong> to inherit attributes and methods from a <strong>parent class</strong>.</p>
<h3><strong>📝 Example: Vehicle Inheriting from a Parent Class</strong></h3>
<pre><code class="language-python">class Vehicle:
    def __init__(self, brand: str, speed: int):
        self.brand = brand
        self.speed = speed

    def move(self) -&gt; str:
        return f"{self.brand} is moving at {self.speed} km/h."

# Car class inherits from Vehicle
class Car(Vehicle):
    def __init__(self, brand: str, speed: int, fuel: str):
        super().__init__(brand, speed)  # Calling parent constructor
        self.fuel = fuel

    def refuel(self) -&gt; str:
        return f"{self.brand} is refueled with {self.fuel}."

# Bike class inherits from Vehicle
class Bike(Vehicle):
    def __init__(self, brand: str, speed: int, helmet: bool):
        super().__init__(brand, speed)
        self.helmet = helmet

car = Car("Toyota", 120, "Petrol")
bike = Bike("Harley Davidson", 80, True)

print(car.move())  # Output: Toyota is moving at 120 km/h.
print(car.refuel())  # Output: Toyota is refueled with Petrol.
print(bike.move())  # Output: Harley Davidson is moving at 80 km/h.
</code></pre>
<p>✅ <strong>Why use inheritance?</strong></p>
<ul>
<li><strong>Avoids redundancy</strong>: <code inline="">Car</code> and <code inline="">Bike</code> reuse <code inline="">Vehicle</code> functionality.</li>
<li><strong>Extends functionality</strong> without modifying the parent class.</li>
</ul>
<hr>
<h2><strong>4. Polymorphism (Different Behaviors for Different Objects)</strong></h2>
<p>Polymorphism allows <strong>methods with the same name</strong> to behave <strong>differently</strong> in different classes.</p>
<h3><strong>📝 Example: Animals Making Different Sounds</strong></h3>
<pre><code class="language-python">class Animal:
    def make_sound(self) -&gt; str:
        return "Some generic animal sound."

class Dog(Animal):
    def make_sound(self) -&gt; str:
        return "Bark!"

class Cat(Animal):
    def make_sound(self) -&gt; str:
        return "Meow!"

# Using polymorphism
animals = [Dog(), Cat(), Animal()]

for animal in animals:
    print(animal.make_sound())  
# Output:
# Bark!
# Meow!
# Some generic animal sound.
</code></pre>
<p>✅ <strong>Why use polymorphism?</strong></p>
<ul>
<li>Allows <strong>flexibility</strong> in method behavior.</li>
<li>Makes code <strong>scalable</strong> when adding new features.</li>
</ul>
<hr>
<h2><strong>5. Abstraction (Hiding Implementation Details)</strong></h2>
<p>Abstraction hides complex <strong>internal logic</strong> and provides a <strong>simpler interface</strong>.</p>
<h3><strong>📝 Example: Payment System</strong></h3>
<pre><code class="language-python">from abc import ABC, abstractmethod

class Payment(ABC):  # Abstract class
    @abstractmethod
    def process_payment(self, amount: float) -&gt; None:
        pass  # Method must be implemented by child classes

class CreditCardPayment(Payment):
    def process_payment(self, amount: float) -&gt; None:
        print(f"Processing credit card payment of ${amount}")

class PayPalPayment(Payment):
    def process_payment(self, amount: float) -&gt; None:
        print(f"Processing PayPal payment of ${amount}")

# Using abstraction
payment1 = CreditCardPayment()
payment1.process_payment(100)  # Output: Processing credit card payment of $100

payment2 = PayPalPayment()
payment2.process_payment(200)  # Output: Processing PayPal payment of $200
</code></pre>
<p>✅ <strong>Why use abstraction?</strong></p>
<ul>
<li><strong>Forces implementation</strong> in child classes.</li>
<li>Hides unnecessary complexity, exposing only <strong>essential</strong> functionality.</li>
</ul>
<hr>
<h1><strong>🚀 Where is OOP Used in the Real World?</strong></h1>

Industry | OOP Use Case
-- | --
Web Development | Django/Flask use OOP to manage users, authentication, and databases.
Game Development | Objects like Player, Enemy, Weapon in Pygame.
Finance & Banking | Account, Transaction, Loan classes in banking systems.
AI & Machine Learning | TensorFlow & PyTorch use objects for Model, Layer, Dataset.
E-commerce | Amazon uses Product, Cart, Order classes.


<hr>
<h1><strong>💡 Final Thoughts</strong></h1>
<p>OOP <strong>makes your code cleaner, reusable, and scalable</strong>. Whether you're building a <strong>web app, a banking system, or an AI model</strong>, OOP is a <strong>powerful</strong> way to structure your code.</p>
<p>Would you like to <strong>build a project using OOP</strong>? 🚀</p></body></html><!--EndFragment-->
</body>
</html>