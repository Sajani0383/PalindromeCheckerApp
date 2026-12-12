# PalindromeCheckerApp

A Java console program that checks whether an entered string reads the same forward and backward, and reports the check duration.

## Features

- UC1–UC2: Start the application and display a hard-coded palindrome result.
- UC3–UC4: Check palindromes by reversing a string or comparing character-array positions.
- UC5–UC8: Demonstrate stack, queue-plus-stack, deque, and linked-list approaches.
- UC9: Check recursively.
- UC10: Ignore letter case and spaces.
- UC11–UC12: Encapsulate the service and select an algorithm with a strategy pattern.
- UC13: Compare algorithm performance.

## How it was built

Developed use case by use case, each on its own feature branch (UC1 → UC13) merged through pull requests.

## Concepts used

The current source uses `Scanner`, string indexing, a two-pointer loop, boolean results, and `System.nanoTime()`. The use-case branches also implement recursion, Java collections, object-oriented services, and the strategy pattern.

## Run

From the repository root (JDK required):

```sh
mkdir -p /tmp/palindrome-classes
javac -d /tmp/palindrome-classes src/PalindromeCheckerApp.java
java -cp /tmp/palindrome-classes PalindromeCheckerApp
```

Enter a string when prompted.
