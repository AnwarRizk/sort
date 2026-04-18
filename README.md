# Sort - TypeScript Sorting Algorithm Project

A TypeScript project demonstrating **Object-Oriented Programming (OOP)** principles and **Design Patterns** through implementation of a sorting algorithm that works with multiple data structures.

## Project Overview

This project implements a **Bubble Sort** algorithm that can sort different data types (numbers, characters, and linked lists) using a unified, extensible interface. It's an excellent example of how abstraction and polymorphism enable reusable, maintainable code.

## Key Concepts Applied

### 1. **Abstract Classes**

The project uses an abstract base class `Sorter` to define the structure of sortable collections:

```typescript
abstract class Sorter {
  abstract length: number;
  abstract compare(leftIndex: number, rightIndex: number): boolean;
  abstract swap(leftIndex: number, rightIndex: number): void;
  sort(): void {
    /* implementation */
  }
}
```

**Why it matters:** Abstract classes enforce a contract that subclasses must implement, ensuring consistency across different data structures.

### 2. **Inheritance & Polymorphism**

Multiple classes extend `Sorter` and provide specific implementations:

- **`NumbersCollection`** - Sorts arrays of numbers
- **`CharactersCollection`** - Sorts strings alphabetically
- **`LinkedList`** - Sorts linked list data structures

Each subclass implements the same methods differently while sharing the same `sort()` algorithm.

**Why it matters:** The same sorting logic works with different data types without modification, demonstrating the power of polymorphism and code reuse.

### 3. **Template Method Pattern**

The `Sorter.sort()` method defines the **algorithm structure** while delegating specific operations to subclasses:

```typescript
sort(): void {
  const { length } = this;
  for (let i = 0; i < length; i++) {
    for (let j = 0; j < length - i - 1; j++) {
      if (this.compare(j, j + 1)) {  // subclass-specific comparison
        this.swap(j, j + 1);         // subclass-specific swap
      }
    }
  }
}
```

**Why it matters:** Separates the algorithm logic from implementation details, making it easy to apply the same algorithm to new data types.

### 4. **Encapsulation**

Each class encapsulates:

- **Data:** Different data types (array, string, linked list nodes)
- **Behavior:** Custom logic for comparing and swapping elements
- **Implementation Details:** Hidden from the caller

```typescript
export class NumbersCollection extends Sorter {
  constructor(public data: number[]) {
    super();
  }
  compare(leftIndex: number, rightIndex: number): boolean {
    return this.data[leftIndex] > this.data[rightIndex];
  }
  // ...
}
```

**Why it matters:** Hides complexity and prevents misuse of the class interface.

### 5. **Interface Segregation**

Although not explicitly defined as TypeScript interfaces, the abstract class enforces a minimal, focused contract:

- `length` - Get collection size
- `compare()` - Comparison logic
- `swap()` - Element swapping logic

**Why it matters:** Each method has a single, well-defined responsibility, making the code easier to understand and test.

### 6. **Bubble Sort Algorithm**

The project implements the **Bubble Sort** algorithm:

- **Time Complexity:** O(n²)
- **Space Complexity:** O(1)
- **Best for:** Small datasets or nearly sorted data

The nested loops and swap logic demonstrate fundamental sorting algorithm concepts:

```typescript
for (let i = 0; i < length; i++) {
  for (let j = 0; j < length - i - 1; j++) {
    if (this.compare(j, j + 1)) {
      this.swap(j, j + 1);
    }
  }
}
```

### 7. **Data Structure Implementations**

#### Arrays (NumbersCollection)

- Direct index-based access O(1)
- Simple swap operation

#### Strings (CharactersCollection)

- Immutable in JavaScript/TypeScript
- Requires converting to array, swapping, then rejoining
- Case-insensitive comparison

#### Linked Lists (LinkedList)

- Sequential access only O(n)
- More complex navigation and node management
- Educational example of linked list operations

### 8. **Separation of Concerns**

Each class has a single responsibility:

- **Sorter:** Define and implement the sorting algorithm
- **NumbersCollection:** Handle number array operations
- **CharactersCollection:** Handle string operations
- **LinkedList:** Handle linked list operations

## Running the Project

### Build TypeScript

```bash
npm run start:build
```

### Run the compiled code

```bash
npm run start:run
```

### Run both simultaneously (watch mode)

```bash
npm start
```

## Code Example

```typescript
// Sort numbers
const numbersCollection = new NumbersCollection([10, 3, -5, 0]);
numbersCollection.sort();
console.log(numbersCollection.data); // [-5, 0, 3, 10]

// Sort characters
const charactersCollection = new CharactersCollection('Xaayb');
charactersCollection.sort();
console.log(charactersCollection.data); // 'aaXxy'

// Sort linked list
const linkedList = new LinkedList();
linkedList.add(500);
linkedList.add(-10);
linkedList.add(-3);
linkedList.add(4);
linkedList.sort();
linkedList.print(); // -10 -> -3 -> 4 -> 500
```

## Design Benefits

✅ **Extensibility:** New sortable data types can be added by simply extending `Sorter`  
✅ **Reusability:** The sorting algorithm is implemented once and works everywhere  
✅ **Maintainability:** Changes to the algorithm only need to be made in one place  
✅ **Testability:** Each class can be tested independently  
✅ **Clarity:** Abstract classes and inheritance make the code structure clear and logical

## Learning Outcomes

By studying this project, you'll understand:

- How to design extensible systems with abstract classes
- How polymorphism enables flexible, reusable code
- The Template Method design pattern in action
- How to implement sorting algorithms
- Strategies for working with different data structures
- SOLID principles in practice
