## Introduction

This page contains brief information about how to configure presence a set of a default methods in a custom Controller.

## Configuration

There are 3 types of Base Controllers:
* [ReadOnly](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Controllers/BasicReadController.cs) controller
* [Full CRUD](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Controllers/BasicCrudController.cs)
* [BULK CRUD](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Controllers/BasicBulkCrudController.cs)

Every application controller derives from one of these base controllers. To switch one or more methods use [`AllowedOperation`](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Attributes/AllowedOperationAttribute.cs) attribute, consider we are having CRUD [`ProfileController`](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.TestApp/Controllers/ProfileController.cs) that must have only a `Read`, `Create` and `Update` operations, example below shows how to configure your controller:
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

To make this feature work, a [`AllowedOperationsConvention`](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Operations/AllowedOperationsConvention.cs) MUST be passed to the [`AddControllers`](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.TestApp/Startup.cs#L106) extension method in your `Startup`:
```csharp
services.AddControllers(options =>
{
    options.Conventions.Add(new AllowedOperationsConvention());
});

Calling endpoints that were not included by the attribute result with the `MethodNotAllowed` status code

```
This configuration also affects `OpenAPI Exploration`, see:
<img alt="Profile does not contain DELETE method" src="https://github.com/user-attachments/assets/72cb4afa-66bf-465b-a1da-896d218a32a5" />
