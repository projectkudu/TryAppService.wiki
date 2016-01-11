There is 1 main REST API in the app that's `/api/resource`

To **get the current resource** assigned to the current logged in user.

```
GET /api/resource
```

To **create a resource** you can do

```
POST /api/resource
{
  //template
}
```
A resource is created based on the template provided. If no template is provided an empty web app is created. 
**A list of available templates** can be retrieved from

```
GET /api/templates
```

A resource is created with a lifetime of 1 hour by default. To **extend the lifetime to 24 hours** you can do the following `POST`. **note**: this can only be called once per resource.

```
POST /api/resource/extend
```

To **download** the Visual Studio `.publishsettings` file 

```
GET /api/resource/getpublishingprofile
```

To **delete** the created resource 

```
DELETE /api/resource
```

