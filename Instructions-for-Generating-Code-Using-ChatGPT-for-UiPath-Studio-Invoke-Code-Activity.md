When requesting ChatGPT to generate code for UiPath's `Invoke Code` activity in C#, please follow these specific instructions:

1. **Avoid Declaring Functions**:
   - Ensure the code is written in a linear, procedural style. Avoid using the `Function` keyword or declaring functions within the main code block.

2. **Initialize Variables and Data Structures at the Beginning**:
   - Declare and initialize all variables and data structures at the start of the code block.

3. **Use Try-Catch for Error Handling**:
   - Wrap critical operations in `try-catch` blocks to handle exceptions gracefully and log errors using `Console.WriteLine`.

4. **Perform All Actions Inline**:
   - Ensure all operations are executed sequentially within the main code block without creating separate methods or functions.

5. **Utilize Console.WriteLine for Debugging**:
   - Include `Console.WriteLine` statements to output variable values and debug information at different stages of the code.

6. **Manipulate JSON Directly**:
   - Use `Newtonsoft.Json.Linq` for JSON operations. Create and manipulate `JObject` and `JArray` directly within the code block.

7. **Reinitialize Collections Instead of Clearing**:
   - Reinitialize collections like `JArray` to ensure they start empty, instead of clearing them.

8. **Use Conditional Checks Before Accessing Dictionary Values**:
   - Check if the dictionary contains the key and that the value is not null or empty before accessing or converting it.

9. **Inline Data Retrieval and Conversion**:
   - Retrieve and convert data from dictionaries inline, using conditional checks and conversions directly within the assignment.

10. **Maintain Clear and Sequential Flow**:
    - Ensure the code flows logically from initialization to execution to final output, maintaining a clear sequence of operations.

11. **Function Declaration Syntax**:
    - When necessary, declare functions at the end of the code