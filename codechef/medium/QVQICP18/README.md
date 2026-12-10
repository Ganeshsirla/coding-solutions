# QVQICP18

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

### Logging User Authentication

In this example, we demonstrate how comments in Java help improve code readability by explaining different parts of the program.

Comments are used to describe the authentication process in a Java program. They indicate each stage, such as validating credentials and granting access, making the code easier to understand. Java supports single-line comments (`//`) for brief explanations.

When executed, the code will display authentication status updates step by step.

```
Starting user authentication...  
Validating user credentials...  
Access granted.  
User authentication completed. 

```

## Solution

**Language:** Java  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-10T09:04:38.316Z  

```java
public class Main {
    public static void main(String[] args) {
        // Start the authentication process
        System.out.println("Starting user authentication...");

        // Validate the user's credentials
        System.out.println("Validating user credentials...");

        // Grant access after successful validation
        System.out.println("Access granted.");

        // Authentication process is finished
        System.out.println("User authentication completed.");
    }
}
```

---

[View on CodeChef](https://www.codechef.com/problems/QVQICP18)