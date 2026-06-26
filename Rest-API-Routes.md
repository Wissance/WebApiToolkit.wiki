## Standard routes

By default all controllers that are derived from `WebApiToolkit` _base controller classes_ have the prefix `~/api/[Controller]`. If we are having an `OrganizationController` class derived from `BasicCrudController`, it has all HTTP endpoints starting from the `/api/Organization` prefix.

## Custom Controller Routes

It is possible to change a prefix in a individual Controllers by setting the `Route` attribute with appropriate template, if we are going to add version to Route it should be done as follows (see the correct import `using Microsoft.AspNetCore.Mvc;` not the `using Microsoft.AspNetCore.Component;`)

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a0b2476e-4cec-4362-9c70-f0e2bea4c4b4" />
