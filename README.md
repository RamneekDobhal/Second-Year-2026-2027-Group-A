# OOP Polymorphism Practical

## Reflection

### 1. What is the difference between the reference type and the object type in `Product p = new Book(...)`?
The reference type is `Product`, which controls which methods can be called using `p`. The object type is `Book`, which is the actual object created at runtime.

### 2. Why does `p.getAuthor()` fail to compile when `p` refers to a Book?
It fails because `getAuthor()` is declared in `Book`, not in `Product`. The compiler checks the reference type (`Product`) when deciding which methods are available.

### 3. Why does `product.calculatePrice()` return different results for different products in the same loop?
Each subclass overrides `calculatePrice()`. Java runs the version belonging to the actual object at runtime. Books receive 10% off, software receives 20% off, electronics receive 5% off, and ordinary products receive no discount.

### 4. What is the purpose of `@Override` and how does it help detect mistakes?
`@Override` tells Java that a method is intended to replace an inherited method. The compiler reports an error if the method does not correctly match a method in the superclass.

### 5. Why did ProductService not need to change when Electronics was introduced?
ProductService stores and processes objects using the Product type. Electronics extends Product, so it can be added to the same collection and its overridden methods are called automatically.

## Expected console output

```text
Java Programming | Base price: 45.0 | Author: John Smith
Final price: 40.50
Video Editor | Base price: 80.0 | Licence: Annual
Final price: 64.00
Notebook | Base price: 10.0
Final price: 10.00
Headphones | Base price: 100.0 | Warranty: 24 months
Final price: 95.00
Wireless Mouse | Base price: 50.0 | Warranty: 12 months
Final price: 47.50
Total: 257.00
```

## Debugger observation — complete this after using IntelliJ

Set a breakpoint on the first `System.out.println(item)` in the debugger exercise. Record what you observe:

- The declared reference type remains `Product`.
- When the variable refers to a Book object, its runtime object type is `Book`.
- After assigning a Software object, its runtime object type changes to `Software`.

## Submission reminder

Run the program in IntelliJ IDEA, check that your output matches the expected output, and add your own debugger observation and screenshots before submitting. Commit and push the project to your Git repository.
