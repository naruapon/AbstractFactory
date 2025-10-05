# Abstract Factory Pattern Example

This project is a simple demonstration of the Abstract Factory design pattern in Java.

## About the Pattern

The Abstract Factory pattern is a creational design pattern that provides an interface for creating families of related or dependent objects without specifying their concrete classes.

This example implements the pattern for a simple GUI factory that can create UI elements (Buttons and Menus) for different operating systems (Windows and macOS).

- **`GUIFactory`**: The abstract factory interface.
- **`WindowsFactory` & `MacFactory`**: Concrete factories that implement `GUIFactory`.
- **`Button` & `Menu`**: Abstract products.
- **`WindowsButton`, `WindowsMenu`, `MacButton`, `MacMenu`**: Concrete products.
- **`Application`**: The client that uses the factory to create a consistent UI.

## How to Run

1.  **Compile the code:**
    Open a terminal in the root directory of the project and run the following command:
    ```bash
    javac -d bin src/*.java
    ```

2.  **Run the application:**
    After compiling, run the `TestDriver` application:
    ```bash
    java -cp bin TestDriver
    ```

    The `TestDriver` is currently configured to use the `WindowsFactory`. You can modify `TestDriver.java` to use `MacFactory` to see the change in behavior.