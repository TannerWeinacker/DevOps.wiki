# Basic Powershell for loop
```
for (<Init>; <Condition>; <Repeat>)
{
    <Statement list>
}
```  


### < Init >
The Init placeholder represents one or more commands that are run before the loop begins. The Init portion can be used to create and initialize a variable with a starting value.  

EXAMPLE:  


### < Condition >
The Condition placeholder represents the portion that resolves to a $true or $false Boolean value. Each time the loop is run, the condition is evaluated, if the statement is $true, the commands in the command block run. This will run until the condition becomes $false.  

EXAMPLE:  



### < Repeat >
The Repeat placeholder represents one or more commands, separated by commas, that are executed each time the loop repeats. This is typically used to modify a variable that is tested inside the Condition.
  
EXAMPLE:  

### < Statement list >
The Statement list placeholder represents a set of one or more commands that are run each time the loop is entered or repeated.  

EXAMPLE: