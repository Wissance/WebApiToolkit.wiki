## Introduction

`Swagger` documentation is using for showing `API` data contract. Documentation is available by URL: `~/swagger/index.html`

## How to use

### Startup Configuration

1. `Swagger` requires the following `Nuget` packages to be installed, see part of `.csproj`-file:
```xml
<ItemGroup>
    <PackageReference Include="Swashbuckle.AspNetCore.SwaggerGen" Version="6.5.0" />
    <PackageReference Include="Swashbuckle.AspNetCore.SwaggerUI" Version="6.5.0" />
</ItemGroup>
```

2. In a Startup.cs your should add `Swagger` generation:
```csharp
services.AddSwaggerGen();
```
3. And switch on Swagger usage in Configure method:
```csharp
 public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
 {
     if (env.IsDevelopment())
     {
         app.UseDeveloperExceptionPage();
     }
            
     app.UseSwagger();
     app.UseSwaggerUI(c =>
     {
          c.SwaggerEndpoint("/swagger/v1/swagger.json", AppName);
     });

     app.UseRouting();

     app.UseEndpoints(endpoints => { endpoints.MapControllers(); });
}
```

### Controllers custom filters
Due to `Wissance.WebApiToolkit` uses base classes with default methods it was complicated to add custom set of filters to every controller, therefore The read method was parameterized with the [TFilter generic parameter](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Controllers/BasicReadController.cs#L47). `TFilter` is implementing interface IReadFilterable that returns Dictionary<string, string> - pairs of parameter name and the value except for the parameters `page`, `size`, `sort` and `order`. If there are **NO additional parameters**, the [EmptyAdditionalFilters](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Data/EmptyAdditionalFilters.cs) should be used.

For the non-default query parameters, let's consider the already well-known `WeatherControl` project and, for example, such a [filter](https://github.com/Wissance/WeatherControl/blob/master/WeatherControl/Wissance.WeatherControl/Filters/MeasurementsFilterable.cs) that has 3 additional parameters. To make these parameters work, we should pass a `Func`-based delegate that uses `TObj` and a [dictionary returned by the filter class](https://github.com/Wissance/WeatherControl/blob/master/WeatherControl/Wissance.WeatherControl/Managers/MeasurementManager.cs#L21). `Measurement.Filter` is the [following class](https://github.com/Wissance/WeatherControl/blob/master/WeatherControl/Wissance.WeatherControl/Helpers/Filtering/MeasurementsFilter.cs).