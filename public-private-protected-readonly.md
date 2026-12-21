Access Modifiers in TypeScript OOP

Access modifiers in TypeScript are used to control how class properties and methods can be accessed. They help protect data and make code more organized and secure. TypeScript has four commonly used access modifiers: public, private, protected, and readonly.

1. Public

public means a property or method can be accessed from anywhere. It can be used inside the same class, in child classes, and through an object outside the class. It is also the default access modifier in TypeScript.


class Student {
  public name = "Rahim";
}

const student = new Student();
console.log(student.name); // Rahim

2. Private

private means a property or method can only be accessed inside the class where it is declared. It cannot be accessed directly from child classes or outside objects.


class Student {
  private age = 20;
}

3. Protected

protected allows a property or method to be accessed inside its own class and its child classes. However, it cannot be accessed directly from outside the class.


class Person {
  protected name = "Rahim";
}

class Student extends Person {
  showName() {
    console.log(this.name);
  }
}

4. Readonly

readonly allows a property to be read but prevents it from being changed after it has been initialized. It can be assigned a value when declared or inside the constructor.


class Student {
  readonly id = 101;
}

