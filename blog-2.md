# How Generics Let You Build Reusable, Strictly Typed Components in TypeScript

## Introduction

One of the most powerful features in TypeScript is **Generics**. They allow you to write functions, classes, and interfaces that work with a variety of data types while still maintaining strict type safety. Without generics, you would either have to duplicate code for every type you need to support or fall back to using `any`, which throws away all type checking. Generics solve this problem elegantly by letting you create flexible, reusable building blocks that adapt to whatever type you pass in — without sacrificing safety.

## The Problem Generics Solve

Imagine you need a function that returns the first element of an array. Without generics, you might write it like this:

```typescript
function getFirstElement(arr: any[]): any {
  return arr[0];
}

const first = getFirstElement([1, 2, 3]);
// first is typed as `any` — TypeScript has no idea it's a number
```

This works, but the return type is `any`. You lose all type information the moment you call the function. TypeScript cannot help you with autocompletion, error checking, or refactoring because it has no clue what type `first` actually is.

## Enter Generics

Generics introduce a **type variable** — a placeholder for a type that gets filled in when you actually use the function. Here is the same function rewritten with generics:

```typescript
function getFirstElement<T>(arr: T[]): T {
  return arr[0];
}

const firstNumber = getFirstElement([1, 2, 3]);       // type: number
const firstString = getFirstElement(["a", "b", "c"]); // type: string
```

The `<T>` is a type variable. When you call `getFirstElement([1, 2, 3])`, TypeScript infers that `T` is `number`, so the return type is automatically `number`. When you call it with strings, `T` becomes `string`. One function, multiple types, full type safety.

## Generic Functions with Constraints

Sometimes you want generics to be flexible, but not *too* flexible. You can use **constraints** to limit what types are allowed. For example, suppose you want a function that reads a property from an object:

```typescript
function getProperty<T extends object, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { id: 1, name: "John Doe", age: 21 };

const userName = getProperty(user, "name");  // type: string, value: "John Doe"
const userId = getProperty(user, "id");      // type: number, value: 1

// getProperty(user, "email");  // Error! "email" does not exist on the user object.
```

Here, `T extends object` ensures the first argument must be an object, and `K extends keyof T` ensures the second argument must be a valid key of that object. If you try to pass a key that does not exist, TypeScript catches the mistake immediately at compile time.

## Generic Interfaces

Generics are not limited to functions. You can use them with interfaces to create reusable data structures:

```typescript
interface ApiResponse<T> {
  status: number;
  message: string;
  data: T;
}

const userResponse: ApiResponse<{ name: string; email: string }> = {
  status: 200,
  message: "Success",
  data: { name: "Alice", email: "alice@example.com" },
};

const numberResponse: ApiResponse<number[]> = {
  status: 200,
  message: "Success",
  data: [1, 2, 3, 4, 5],
};
```

The `ApiResponse` interface can wrap any kind of data. The `data` field adapts to whatever type you specify, while `status` and `message` stay the same. This is far better than creating separate interfaces like `UserApiResponse`, `NumberApiResponse`, and so on.

## Generic Classes

You can also build entire classes around generics. A common example is a simple collection or storage class:

```typescript
class DataStore<T> {
  private items: T[] = [];

  addItem(item: T): void {
    this.items.push(item);
  }

  getItems(): T[] {
    return [...this.items];
  }

  getItemByIndex(index: number): T {
    return this.items[index];
  }
}

const stringStore = new DataStore<string>();
stringStore.addItem("Hello");
stringStore.addItem("World");

const numberStore = new DataStore<number>();
numberStore.addItem(42);
numberStore.addItem(100);
```

The `DataStore` class works with any type. When you create a `DataStore<string>`, only strings can be added. When you create a `DataStore<number>`, only numbers are allowed. The logic is written once, but it adapts to any type you need.

## Why Not Just Use `any`?

It is tempting to skip generics and use `any` for flexibility. But the difference is significant:

| Approach   | Type Safety | Autocompletion | Catches Bugs at Compile Time |
| ---------- | ----------- | -------------- | ---------------------------- |
| `any`      | No          | No             | No                           |
| Generics   | Yes         | Yes            | Yes                          |

With `any`, you trade convenience for correctness. With generics, you get both convenience and correctness at the same time.

## Conclusion

Generics are one of the core features that make TypeScript truly powerful. They let you write functions, interfaces, and classes that are flexible enough to handle multiple types while remaining strictly type-safe. Instead of duplicating code for every type or giving up safety with `any`, generics allow you to write it once and let TypeScript handle the rest. Whether you are building utility functions, API response wrappers, or data structures, generics should be one of the first tools you reach for. They keep your code clean, reusable, and reliable.
