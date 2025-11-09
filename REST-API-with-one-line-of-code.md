## Introduction

This page describes how to use and what limitations `Wissance.WebApiToolkit` has when we are speaking about _**the one-line controller feature**_ . Adding a controller in one line occurs without declaring a controller class, thereby we are free from declaring new types in the application and save our time on writing code.

## Limitations

This feature imply following limitations:
1. At the current version, the 1-line controller feature is working only with the `EntityFaramework` related manager class.
2. For this feature, we are using either [SimplifiedEfModelManager](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Ef/Managers/SimplifiedEfModelManager.cs) or [FullEfModelManager](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Ef/Managers/FullEfModelManager.cs). In case of  `SimplifiedEfModelManager` `DTO` and `Entity` are the same class. This simplification reduces factory parameters. But `FullModelManager` requires [`ManagerConfiguration`](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Ef/Configuration/ManagerConfiguration.cs)
3. Temporarily we are not having authorization for one line controller until [this issue](https://github.com/Wissance/WebApiToolkit/issues/53) is resolved

## How to use

1. Prepare `Entity` class implemented `IModelIdentifiable<T>`
2. Get a Controller `Assembly` via the [`AddSimplifiedAutoController`](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Ef/Extensions/ServiceCollectionExtensions.cs)
and pass:
    * Class that derives `DbContext` (`EntityFramework`)
    * Name of Resource = Name of a Controller without the "Controller" suffix that is using in route -> `api/[Controller]`
    * enum that specifies controller type: `ReadOnly`|`FullCrud`|`Bulk`

Example of an instantiation of a controller in one line, split to 2 for the better visual perception:
```csharp
private void ConfigureWebApi(IServiceCollection services)
{
    ServiceProvider provider = services.BuildServiceProvider();
    // in one line
    Assembly stationControllerAssembly = services.AddSimplifiedAutoController<StationEntity, Guid, EmptyAdditionalFilters>(provider.GetRequiredService<ModelContext>(), "Station", ControllerType.FullCrud, null, provider.GetRequiredService<ILoggerFactory>());
            
    services.AddControllers().AddApplicationPart(sensorControllerAssembly).AddControllersAsServices();
}
```

The full example could be found here:
1. [Usage of Simplified Manager](https://github.com/Wissance/WeatherControl/blob/master/WeatherControl/Wissance.WeatherControl.SemiAuto.WebApi/Startup.cs)
2. [Usage of Fully defined Manager](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.TestApp/Startup.cs#L96)



