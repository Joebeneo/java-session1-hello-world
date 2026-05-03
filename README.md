# Java Session 1 — Hello World

## What is Java?

Java is a high-level, object-oriented, platform-independent programming language first released by Sun Microsystems in 1995. It follows the principle of **"Write Once, Run Anywhere"** — meaning Java code compiled on one operating system can run on any other operating system that has a Java runtime installed, without modification.

Java is widely used for building web applications, Android apps, enterprise software, desktop applications, and more.

---

## JDK vs JRE vs JVM

Understanding these three terms is essential before writing your first Java program.

### JVM — Java Virtual Machine
The JVM is the engine that **runs** Java programs. It takes compiled Java bytecode (`.class` files) and executes it on your machine. The JVM is what makes Java platform-independent: as long as a JVM exists for your OS, your compiled Java program can run there.

- Handles memory management (garbage collection)
- Executes bytecode instruction by instruction
- Is part of both the JRE and the JDK

### JRE — Java Runtime Environment
The JRE is the **minimum environment needed to run** a Java application. It includes:
- The JVM
- Core Java class libraries (standard API)

If you only need to **run** Java programs (not write or compile them), the JRE is all you need.

### JDK — Java Development Kit
The JDK is the **full toolkit for developing** Java applications. It includes:
- Everything in the JRE
- The Java compiler (`javac`) to turn `.java` source files into `.class` bytecode
- Development tools: debugger, archiver (`jar`), documentation generator (`javadoc`), and more

If you want to **write and compile** Java code, you need the JDK.

### Summary Table

| Component | Runs Java | Compiles Java | Includes     |
|-----------|-----------|---------------|--------------|
| JVM       | Yes       | No            | —            |
| JRE       | Yes       | No            | JVM + libs   |
| JDK       | Yes       | Yes           | JRE + tools  |

---

## How to Compile and Run a Java Program from the Command Line

### Prerequisites
Make sure you have the JDK installed. Verify with:

```bash
java -version
javac -version
```

Both commands should print a version number (e.g., `java 17.0.x`).

### Step 1 — Write your Java source file

Create a file named `HelloWorld.java`:

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

> The file name **must** match the class name exactly, including capitalization.

### Step 2 — Compile

Run the Java compiler to produce a `.class` bytecode file:

```bash
javac HelloWorld.java
```

If successful, a file named `HelloWorld.class` will appear in the same directory.

### Step 3 — Run

Execute the compiled program using the JVM:

```bash
java HelloWorld
```

> Do **not** include `.class` or `.java` when running — just the class name.

### Expected Output

```
Hello, World!
```

---

## Files in This Repository

| File              | Description                              |
|-------------------|------------------------------------------|
| `HelloWorld.java` | A simple Java program that prints Hello  |
| `README.md`       | This guide                               |
