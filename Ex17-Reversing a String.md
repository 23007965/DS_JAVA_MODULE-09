# Ex17 Reversing a String Using Stack Data Structure

## AIM:
To write a Java program that reverses an input string using a stack, without using built-in reverse functions.

## Algorithm

1. Start the program.
2. Read the input string from the user.
3. Create an empty stack of characters.
4. Traverse the string and push each character onto the stack.
5. Pop each character from the stack and append it to a new string — this gives the reversed string.
6. Display the reversed string.
7. Stop the program.

## Program:
```
Program to reverses an input string using a stack
Developed by: P PARTHIBAN
RegisterNumber: 212223230145
```
```java
import java.util.Scanner;
import java.util.Stack;

public class ReverseStringWithStack {

    public static String reverseString(String input) {
        Stack<Character> stack = new Stack<>();
        for (int i = 0; i < input.length(); i++) {
            stack.push(input.charAt(i));
        }

        StringBuilder reversed = new StringBuilder();
        while (!stack.isEmpty()) {
            reversed.append(stack.pop());
        }

        return reversed.toString();
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String input = scanner.nextLine();

        String reversed = reverseString(input);

        System.out.println(reversed);

        scanner.close();
    }
}

```

## Output:

<img width="1032" height="344" alt="image" src="https://github.com/user-attachments/assets/24b89220-5d7c-445a-bcf9-c5feb0f61126" />


## Result:
Thus, the program successfully reverses the given string using a stack without relying on built-in reverse functions.
