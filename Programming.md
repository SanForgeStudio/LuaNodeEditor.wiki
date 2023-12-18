# Programming With Nodes?
To program with these nodes we first have to understand some basic logic about Lua. Like most programming and scripting languages, you have variables, functions, operators, Control Structures etc, you are probably wondering why should I use nodes?


To give an example our nodes act the same as writing the logic itself only visually.
Meaning if I want to build a simple mathmatical script to divide something using a function, we can see how this unfolds.


## Creating a DivideBy script

To begin we start with a Entry node to start your script.

<img width="100" alt="entrynode" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/9184659d-64d2-4cc5-ad1f-9e681f432d55">

Then you can add and connect a Variable Table, to create 1 or multiple variables.

<img width="304" alt="Connect 1" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/a0869124-c1eb-4626-80d6-94967c4b6210">

We call the table a Divider and add a variable entry called Divide with a value of 500, it can be any nummeric value that you want.
By having just that node it can already give you a output when generating your code

*Generated syntax results*
```Lua
-- Added the Variable table
local Divider = { 
    Divide = 500,
}
```
*If you did that successfully the code above should also be your generated code syntax.*

To continue we can create a function declaration and a function call node to insert further logic. I call my function `Calculator` As it will have the division logic inserted.

<img width="500" alt="addingfunctionlogic" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/193a6ef9-677f-41f4-b149-b2cbeceaad2a">

*Generated syntax results*
```Lua
local Divider = {
    Divide = 500,
}
local function Calculator() -- added the function
end
Calculator() -- Added the function call
```
*If you did that successfully the code above should also be your generated code syntax.*

Next you can add a single variable node to specify the Variable Table and the Variable value name by adding the value statement `Divider.Divide` I called this variable `Splicer`.

<img width="500" alt="addedvariable" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/ac51b46d-0427-4cc9-b08d-fef179c30950">

*Generated syntax results*
```lua
local Divider = {
    Divide = 500,
}
local function Calculator()
    local Splicer = Divider.Divide -- added the variable
end
Calculator()
```
*If you did that successfully the code above should also be your generated code syntax.*

After you added the variable you can simply add a Divide and a Print node, and hook them to eachother like the sample image, this simply allows to print the divided number in 2, to any lua compiler.

<img width="500" alt="finalresult" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/8c1176f6-6ec0-4554-ac57-4810499bea8b">

*Final generated syntax results*
```lua
local Divider = {
    Divide = 500,
}
local function Calculator()
    local Splicer = Divider.Divide
    print(Splicer / 2) -- Added the print and divide operation.
end
Calculator()
```
*If you did that successfully the code above should also be your generated code syntax.*

If you did all of this then you have succesfully divided 500 in 2 using pure visual logic. You can use any online Lua compiler to check out the results.
in which the output will be 250. So to challenge yourself more, make it more advanced, why not try it with a forloop or a while loop😃 




