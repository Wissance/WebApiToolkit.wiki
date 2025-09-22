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

### Controllers filters
Due to `Wissance.WebApiToolkit` uses base classes with default methods it was complicated to add custom set of filters to every controller, therefore The read method was parameterized with the [TFilter generic parameter](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Controllers/BasicReadController.cs#L47). `TFilter` is implementing interface IReadFilterable that returns Dictionary<string, string> - pairs of parameter name and the value except for the parameters `page`, `size`, `sort` and `order`. If there are **NO additional parameters**, the [EmptyAdditionalFilters](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Data/EmptyAdditionalFilters.cs) should be used.