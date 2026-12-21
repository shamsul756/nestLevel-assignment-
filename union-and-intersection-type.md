Combining Union (|) and Intersection (&) Types in TypeScript

In TypeScript, Union (|) and Intersection (&) types are used to combine different types. They help us write flexible and reusable code.

1. Union Type (|)

A Union type means OR. It allows a variable to hold a value of one type or another. For example, a variable can accept a string or a number.


let userId: string | number;

userId = "101";
userId = 101;

// Both are valid


Here, userId can store either a string or a number.

2. Intersection Type (&)

An Intersection type means AND. It combines multiple types into one type. An object must contain all the required properties from those types.


type User = {
  name: string;
  age: number;
};

type Employee = {
  salary: number;
  department: string;
};

type Staff = User & Employee;

const staff: Staff = {
  name: "Rahim",
  age: 25,
  salary: 30000,
  department: "IT"
};

console.log(staff);


Here, the Staff type combines both User and Employee. So, the object must have all four properties.

3. Combining Union and Intersection

We can also use both types together in a practical example.


type Admin = {
  name: string;
  role: "admin";
};

type Customer = {
  name: string;
  role: "customer";
};

type User = (Admin | Customer) & {
  id: number;
};

const user: User = {
  id: 101,
  name: "Rahim",
  role: "admin"
};


Here, the user must have an id and must match either the Admin or Customer type.

