# Getting Started
To get started with programming within the Lua Node Editor, you first have to understand what nodes we currently have and how they function.

## What are nodes?
Nodes are graphical elements or building blocks that represent operations, functions etc. These nodes are connected together in a visual workspace to create a program or application. Visual programming makes programming more accessible, especially for individuals who may not be familiar with traditional text based coding.


# Meaning of Node Colors




# Integrated Nodes
To begin with the type of nodes, we have a current total of 34 integrated nodes. 
that exist within the editor at the moment, you can see all the current nodes below.


| Node Name | Function | Node Sample | Status |
| ----------| -------- | ------------ |------------ |
| Entry Node | Entry for your script |<img width="100" alt="Entry Node" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/8bcb99a3-d5c5-4afc-9d87-952502406282">| Success |
| Function Declaration | For declaring a function | <img alt="Function Declaration" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/746cadf4-da37-4e96-b2d0-9c90c62cf37f" width="100" />| Being Modified |
| Function Call| To call a function | <img width="100" alt="Function Call" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/943757d4-5174-4dc9-a42f-b4570e37b6a4"> | Being Modified |
| Variable Table | To have multiple variables |<img width="100" alt="Table" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/c96a84c0-fd8a-4998-a435-f12287655a40">| Success |
| Variable | Invidual variable |<img width="100" alt="variable" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/c369b94f-6965-4a2b-9050-f2ed0f7f8dfa">| Being Modified |
| Expression | To express a value |<img width="100" alt="expression" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/163e8b24-6c84-4c01-b437-2dc0b6d89b24">| Success |
| For Loop | Executes a set of statements repeatedly.  | <img width="100" alt="forloop" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/655d9693-2074-47c3-957a-ef823b21798b">| Success |
| Else | Represents an "else" condition in conditional statements. |<img width="100" alt="else" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/ce711b1d-e7b4-42dc-8270-4825b84a8195">| Success |
| While Loop | The While Loop executes a set of statements repeatedly as long as a specified condition is true. |<img width="100" alt="whileloop" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/8f508141-a6a1-4168-9bfd-f10c82252147">| Success|
| If |  Represents a conditional statement that executes a node if a specified condition is true. | <img width="100" alt="if" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/3c0ac600-20d6-4f0e-96a2-deec8c1dd29c"> | Success |
| Else If | Represents an "else if" condition in conditional statements, allowing for additional conditions to be checked. |<img width="100" alt="elseif" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/73369e7b-3451-4139-b2be-797fd8c5861d">| Success |
| Iterate Pairs | Used for iterating through pairs in a collection or data structure.  |<img width="100" alt="Pairs" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/dcfb9e0f-2df2-4a2e-8a6e-a52432b5cf29">| Success |
| Iterate IPairs | Used for iterating through indexed pairs in a collection or data structure. |<img width="100" alt="Ipairs" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/c5f9a819-cedc-45b6-b7db-d7d65e6e5025">| Success |
| Divide | Performs a division operation. |<img width="100" alt="Divide" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/205c9a7c-0af1-4ad5-9a61-2641c2835a35">| Success |
| Modulus | Performs a modulus operation. |<img width="100" alt="Modulus" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/bea3e37d-d513-4775-bb78-7de815e1cf2a">| [New](https://github.com/SanForgeStudio/LuaNodeEditor/issues/23) |
| Multiply | Performs a multiplication operation. |<img width="100" alt="Multiply" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/6d72458e-1d74-458c-b2ef-ab0ddeff1d66">| Success |
| Add | Performs an addition operation. |<img width="100" alt="Add" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/8fd37170-51f5-4830-9e52-a2fb9503dae9">| Success |
| Substract | Performs a subtraction operation.|<img width="100" alt="Substract" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/dea7a358-b409-4967-8058-aadaf63bb08f">| Success |
| Greater | Checks if one value is greater than another. | <img width="100" alt="Greater" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/9f91af41-263b-45a5-aaa6-a5e25f15b618">| Success |
| Greater or equal | Checks if one value is greater than or equal to another. |<img width="100" alt="GreaterOrEqual" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/92f3f1f8-a91d-4364-8431-078f1e7c374c">| Success |
| Less | Checks if one value is less than another. |<img width="100" alt="Less" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/b8e49f50-a905-4251-8250-10f9a2df0a62">| Success |
| Less or equal | Checks if one value is less than or equal to another. |<img width="100" alt="LessOrEqual" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/e4515432-f57e-456f-9770-9d6a639e128e">| Success |
| Equal | Checks if two values are equal. |<img width="100" alt="Equal" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/75a6d8bb-e31d-41ee-8d81-574c50ef3781">| Success |
| Not Equal | Checks if two values are not equal. |<img width="100" alt="NotEqual" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/a521e768-9834-47de-b517-e849880f1ada">| Success |
| And | Performs a logical AND operation.|<img width="100" alt="AND" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/320a2ad6-5597-4962-b9e0-072e5cea9261">| Success |
| Not | Performs a logical NOT operation.|<img width="100" alt="NOT" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/f178dcb6-e731-4c18-b329-505babda1a50">| [New](https://github.com/SanForgeStudio/LuaNodeEditor/issues/22) |
| Or | Performs a logical OR operation. |<img width="100" alt="OR" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/686c1654-1385-4c75-994f-aa7a9b613819">| Success |
| Print | Outputs information to the console or another output stream. | <img width="100" alt="Print" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/703de525-80f3-417c-8906-115622fb0fb9">| [Needs new update](https://github.com/SanForgeStudio/LuaNodeEditor/issues/9)|
| Return | Exits a function and returns a value. |<img width="100" alt="Return" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/409d86e8-ed17-4674-b844-6f877ee83d8c">| Success |
| Assign | Assigns a value to a variable. |<img width="100" alt="Assign" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/a14e18d5-0646-4677-b1d7-6ea7b11d582b">| Success |
| Index Table | Retrieves a value from an array or table using an index. |<img width="100" alt="IndexTable" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/4c7a588f-7343-459a-a911-7ef748c0247c">| Success |
| Index Table by key | Retrieves a value from a table using a key.  |<img width="100" alt="IndexTableKey" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/94a2f62c-8445-44d8-8636-f2c664a27e87">| Success |
| Concat | Concatenates two or more strings or values. |<img width="100" alt="Concat" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/99877a5a-8bcd-4149-8934-0350e2a609f9">| Success |
| Chain Expression | a chain expression typically refers to a series of method or function calls performed consecutively on the result of the previous call | <img width="110" alt="ChainExpression" src="https://github.com/SanForgeStudio/LuaNodeEditor/assets/97965051/e7c41064-fa2e-4975-865c-5b9b93f65ae4"> | Success|
