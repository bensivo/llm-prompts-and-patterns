# Development Guidelines

How do I….
- Implement data validity checks:
    - Define in human language many possible ways you suspect your data pipeline may fail (errors in logic, propagated errors in inputs)
    - Create a set of functions checking for each of those failure modes, returning either pass/fail/warning. 
    - Run the validity checks after each pipeline execution, and print the results.
- Implement UAT:
    - Define a set of human understandable test cases, built on the output dataset, what a sme would do to validate the correctness of the data, incline spot checks, looking for invalid records, and testing specific aggregations with potential known values
    - Define functions that “implement” those test cases, visualizing some aspect of the data in a way a human could verify it
    - Run all functions, and have a human sign off that the results are in line with expectations
- Document my pipeline
    - An overview with inputs, key operations, and outputs
    - Sample inputs and sample outputs
    - Description of every field in the output
    - Deep dives in all the business logic behind the datasets involved. Especially behind the operations
    - Notes on deployment / running
