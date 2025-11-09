### 1 Introduction

`Wissance.WebApiToolkit` is a set of libraries that helps to build `WebAPI` faster with a standardized manner and approach. We told `WebAPI` therefore we mean not only `REST` but also `gRPC` and `SignalR` too. `Wissance.WebApiToolkit` is well structured and contains reusable parts that allow you to combine them and extend default behavior. Core interfaces of `Wissance.WebApiToolkit` are independent from any specific technology and could be easily implemented with different techologies. There are full examples of usage, see [Examples](https://github.com/Wissance/WebApiToolkit/wiki/Wissance.WebApiToolkit-wiki#5-examples) section

### 2 Solution structure (libraries)

Solution contains multiple projects, **the most important** are:
1. [`Wissance.WebApiToolkit.Core`](https://github.com/Wissance/WebApiToolkit/tree/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core) core interfaces and classes that minimally depend on libs and frameworks that are not part of FCL.
2. [`Wissance.WebApiToolkit.Ef`](https://github.com/Wissance/WebApiToolkit/tree/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Ef) implementations of base Core interfaces based on **`EntityFramework`** for managing persistent data
3. [`Wissance.WebApiToolkit.Data`](https://github.com/Wissance/WebApiToolkit/tree/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Data) contains core data interfaces
4. [`Wissance.WebApiToolkit.AWS.S3`](https://github.com/Wissance/WebApiToolkit/tree/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.AWS.S3) implementation of the [`IFileManager`](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Managers/IFileManager.cs) and other utils for working with files and directories with different S3 Cloud services (`AWS`, `Cloudflare R2`, `Yandex` and many others compatible by `API` with `Amazon`)

### 3 Wissance.WebApiToolkit structure and components

`Wissance.WebApiToolkit` structure is shown in the picture below:

![WebApiToolkitStructure](https://github.com/Wissance/WebApiToolkit/blob/master/docs/WebApiToolkitStructure.png)

There are following main concepts:
1. The system is split on 3 main levels: `DTO`/`Message`, `Controller`/`Service`, and `Manager`
2. All controller base operations are related to a specific `TObj` class (same for all operations).
3. The result of the operation is represented with a `DTO`/`Message` object except for the `Delete` operation.
4. There is an additional branch (file management) that does not yet have a generic controller (maybe in the future)
5. Translation from `TObj` to `TRes` and back is performed by [`Factory`](https://github.com/Wissance/WebApiToolkit/wiki/Factories) classes

Therefore the main algorithm to create Application with `WebApiToolkit`:
Therefore, the main algorithm to create an application with `WebApiToolkit`:
1. Create a set of entity classes (`TObj`/`TData`) that implements the [`IModelIdentifiable`](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Data/Entity/IModelIdentifiable.cs) interface
2. Create a set of entity representations as `TRes` (`DTO`) like `TRes Create(`TObj` entity)`
3. Create a set of manager classes for pairs (`TRes`, `TObj`)
4. Create controllers that derives from [`BasicReadController`](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Controllers/BasicReadController.cs), [`BasicCrudController`](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Controllers/BasicCrudController.cs), or [`BasicBulkCrudController`](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Core/Controllers/BasicBulkCrudController.cs) or service corresponding to these Controllers classes.

Using `Wissance.WebApiToolkit.Ef` we can simplify all these steps and create controllers just with one line of code and `TObj` entity classes, but **there are some limitations** to such instant `API` creation; see [here](.add-when-ready)

### 4 Key Features

1. Manager classes are using both for `gRPC` services and `REST API` Controllers, **supports BULK-operations**
2. `Wissance.WebApiToolkit` has implementation of manager class that allows you **to run the most popular solution, **- `REST` Controllers with `EntityFramework` **quickly** and even [in 1 line of code](https://github.com/Wissance/WebApiToolkit/wiki/REST-API-with-one-line-of-code)
3. Paging and sorting works with `Ef` out of the box
4. GET-methods filtering allows extending filters to controllers using the same method of base class; therefore, it could be easily reused, and such extending is supported by `Swagger`, all parameters are displaying
5. Contains file manager and implementation baseds on [Web Folder](https://github.com/Wissance/WebApiToolkit/wiki/File-management-(Web-folders,-S3-Cloud-services-and-other)#web-folders) and [Cloud S3](https://github.com/Wissance/WebApiToolkit/wiki/File-management-(Web-folders,-S3-Cloud-services-and-other)#aws-s3-compatible-cloud-services)

### 5 Examples

There are a lot of different examples; the sections `5.1` and `5.2` show more theoretical description. There is the [WeatherControl](https://github.com/Wissance/WeatherControl) project that contains multiple examples on the same data.
Fully prepared projects:
1. [`REST API` with **Entity Framework**](https://github.com/Wissance/WeatherControl/tree/master/WeatherControl/Wissance.WeatherControl)
2. [`REST API` with **edgedb**](https://github.com/Wissance/WeatherControl/tree/master/WeatherControl/Wissance.WeatherControl.WebApi.V2)
3. [`REST API` with **Entity Framework** with automatic Controllers](https://github.com/Wissance/WeatherControl/tree/master/WeatherControl/Wissance.WeatherControl.SemiAuto.WebApi)

#### 5.1 REST API

Even we have in this solution [TestApp](https://github.com/Wissance/WebApiToolkit/tree/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.TestApp) project with very basic implementation of [`REST API`](https://github.com/Wissance/WebApiToolkit/tree/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.TestApp/Controllers) and [`gRPC`](https://github.com/Wissance/WebApiToolkit/tree/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.TestApp/WebServices/Grpc) services we have additional minimal examples in docs:
1. [ReadOnly Controller](https://github.com/Wissance/WebApiToolkit/wiki/REST-Controllers-examples#11-readonly-rest-controller)
2. [FullCRUD Controller](https://github.com/Wissance/WebApiToolkit/wiki/REST-Controllers-examples#12-fullcrud-rest-controller)
3. [Bulk Controller](https://github.com/Wissance/WebApiToolkit/wiki/REST-Controllers-examples#13-bulk-rest-controller)

### 5.2 gRPC

We have not yet so much examples for `gRPC` as for `REST API` but we anyway there is a [full example](https://github.com/Wissance/WebApiToolkit/wiki/gRPC-service-example)

### 6. FAQ

1. How to use `Authentication` and `Authorization` ? See answer [here](https://github.com/Wissance/WebApiToolkit/wiki/Authentication-and-Authorization)
2. Is this lib compatible with `Swagger`? See answer [here](https://github.com/Wissance/WebApiToolkit/wiki/Swagger-usage)
3. How to add a custom (non-standard) method? See answer [here](https://github.com/Wissance/WebApiToolkit/wiki/Controller-and-Manager-Extension#extend-controller-and-add-additional-endpoints)
4. How to implement event-driven logic? See answer [here](https://github.com/Wissance/WebApiToolkit/wiki/Event%E2%80%90driven-logic)
5. Could I use another database technology, not only the `Entity Framework`? See answer [here](https://github.com/Wissance/WebApiToolkit/wiki/IModelManager-implementation-with-other-technologies)
6. Is it possible to set many-2-many relations during `Create`/`Update` entities with `EntityFramework`? Yes, you could see [this page](https://github.com/Wissance/WebApiToolkit/wiki/Factories)