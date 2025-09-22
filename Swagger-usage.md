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