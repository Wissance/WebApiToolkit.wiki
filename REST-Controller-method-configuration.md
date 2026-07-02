## Introduction

This page contains brief information about how to configure presence a set of a default methods in a custom Controller.

## Configuration

There are 3 types of Base Controllers:
* [ReadOnly](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Controllers/BasicReadController.cs) controller
* [Full CRUD](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Controllers/BasicCrudController.cs)
* [BULK CRUD](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Controllers/BasicBulkCrudController.cs)

Every application controller derives from one of these base controllers. To switch one or more methods use `AllowedOperation` attribute, consider we are having CRUD `ProfileController` that must have only a `Read`, `Create` and `Update` operations, example below shows how to configure you controller:
```csharp
    [AllowedOperation(ControllerOperation.Read | ControllerOperation.ReadOne | 
                      ControllerOperation.Create  | ControllerOperation.Update)]
    public sealed class ProfileController : BasicCrudController<ProfileDto, ProfileEntity, int, EmptyAdditionalFilters>
    {
        public ProfileController(ProfileManager manager)
        {
            Manager = manager;
        }
    }
```