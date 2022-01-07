## How can I inspect errors in my SageMath code?

One easy trick is to insert `raise Exception(variable_name)` before where you think the error occurs. Then a fresh preview will error out with the value of `variable_name` as its output.