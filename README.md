Longest Valid Parentheses

Problem Description
Given a string containing only opening `(` and closing `)` parentheses, the goal is to find the length of the longest substring that forms a valid pair of parentheses.

A valid parentheses substring means every opening bracket has a matching closing bracket in the correct order.

Examples

Example 1
- Input: `(()`
- Output: `2`
- Explanation: The longest valid substring is `()`.

Example 2
- Input: `)()())`
- Output: `4`
- Explanation: The longest valid substring is `()()`.

Example 3
- Input: `""`
- Output: `0`
- Explanation: An empty string has no valid parentheses.

Approach
I solved this problem using a Stack in C++.

The idea is to store the indices of parentheses instead of storing the characters.

- First, push `-1` into the stack as the starting reference index.
- If the current character is `(`, push its index into the stack.
- If the current character is `)`, pop the top element.
- If the stack becomes empty, push the current index as the new reference point.
- Otherwise, calculate the length of the valid substring and update the maximum length.

This approach helps find the longest valid parentheses substring efficiently.

Complexity Analysis
- Time Complexity: O(n) – Each character is processed once.
- Space Complexity: O(n) – The stack may store up to n indices.

Technology Used
- Programming Language: C++
- Data Structure: Stack

 How to Run

1. Clone this repository.
2. Compile the C++ file.
3. Run the program and provide the input string.

bash
g++ main.cpp -o main
./main


Conclusion
This solution uses a stack-based approach to find the longest valid parentheses substring efficiently. It handles all the given examples and works within the problem constraints.
