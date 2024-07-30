Based on your description, it seems like you are dealing with a Recurrent Neural Network (RNN) that has a condition to break the loop if `ct > at * 10`, and you are observing that the output time of 36 seconds is not correct.

Here is a general approach to troubleshoot this issue:

1. **Check the Condition Logic**:
   - Ensure that the condition `if ct > at * 10` is logically correct for your use case. Verify that `ct` (current time) and `at` (a reference time or another variable) are being calculated and compared correctly.
   
2. **Understand the Variables**:
   - Make sure you understand what `ct` and `at` represent in your context. If `ct` is the current time and `at` is a fixed reference time or an average time, ensure they are being updated and used correctly in your RNN loop.

3. **Debug the Loop**:
   - Add debug statements to print the values of `ct` and `at` at each iteration. This will help you see how these values change over time and why the condition might be triggering incorrectly.
   - Example:
     ```python
     for t in range(max_time_steps):
         # Your RNN logic here
         print(f"Time step: {t}, ct: {ct}, at: {at}")
         if ct > at * 10:
             print("Breaking the loop")
             break
     ```

4. **Check the Time Measurement**:
   - Ensure that the time measurement for `ct` is accurate. If you are using a function to get the current time, make sure it is returning the correct value.

5. **Review the Output Time Calculation**:
   - If the output time of 36 seconds is not correct, review how this time is being calculated. Ensure that the calculation logic is correct and that it is being measured from the correct start and end points.

6. **Test with Different Scenarios**:
   - Test your RNN with different input scenarios to see if the issue is consistent or if it varies with different inputs. This can help identify if the problem is with specific inputs or a general issue with the logic.

If you provide more specific details or code snippets, I can give more targeted advice.