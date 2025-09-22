## Introduction

`Swagger` documentation is using for showing `API` data contract. Documentation is available by URL: `~/swagger/index.html`

## How to use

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