### Coding Conventions  

[Microsoft Official C# Converntions](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)  

Unit Tests:  

public void FunctionName_ParameterType_ExpectedBehavior()
{
}

Names:  

Use CRUD verbs (Create, Update, Delete, Get) for Repositories and Service.  
Use HTTP verbs (Post, Put, Get, Delete) for Controllers.

Models:  
Id - For primary keys  
ModelNameId - For identifier