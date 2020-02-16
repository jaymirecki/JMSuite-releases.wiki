## Testing
**v1.0.0-beta.1**<br>
**Filename: JMSuite.Testing.dll**<br>
[Development Repository](https://github.com/jaymirecki/JMSuite-Testing-Module)
### Documentation
<b>CheckExpect()</b><br>
Parameters: string testName, 
            string testInput(), 
            string expectedOutput <br>
Returns: void <br>
Runs testInput and compares the result with expectedOutput.

<b>CheckExpectTimed()</b><br>
Parameters: string testName, 
            string testInput(), 
            string expectedOutput <br>
Returns: void <br>
Runs testInput, compares the result with expectedOutput, and reports the time for the test to run.

<b>ReportTestResults()</b><br>
Parameters: none <br>
Returns: void <br>
Reports the results of all tests to the console.

### Example Usage
```
using JMSuite;
...
void Foo() {
    JMSuite.Testing.CheckExpect("Example Test", 
                                ExampleTestFunction,
                                "Foo");
    JMSuite.Testing.CheckExpectTimed("Example Test Timed", ExampleTestFunction, "Foo");
    JMSuite.Testing.ReportTestResults();
}
string ExampleTestFunction() {
    return "Foo";
}
```

### Change Log
v1.0.0-beta.2
* Ability to time a CheckExpect

v1.0.0-beta.1
* Ability to CheckExpect and report test results at then end of the testing program.