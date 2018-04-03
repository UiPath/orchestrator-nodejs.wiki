# `Orchestrator` class

### Constructor

```Javascript
var orchestratorInstance = new Orchestrator({
    tenancyName: string (optional),
    usernameOrEmailAddress: string (required),
    password: string (required),
    hostname: string (required),
    isSecure: boolean (optional, default=true),
    port: integer (optional, [1..65535], default={443,80} depending on isSecure),
    invalidCertificate: boolean (optional, default=false),
    connectionPool: number (optional, 0=unlimited, default=1)
});

// Example
var orchestratorInstance = new Orchestrator({
    usernameOrEmailAddress: 'admin',
    password: 'Password!',
    hostname: 'orchestrator.mydomain.com'
});
```

### `switchOrganizationUnitId` method

```Javascript
orchestratorInstance.switchOrganizationUnitId(organizationUnitId: number);

// Example
orchestratorInstance.switchOrganizationUnitId(5);
```

### Generic HTTP methods

```Javascript
orchestratorInstance.get(path: string, query: Object, function(err: Error, res: Object));
orchestratorInstance.post(path: string, data: Object, function(err: Error, res: Object));
orchestratorInstance.put(path: string, data: Object, function(err: Error, res: Object));
orchestratorInstance.patch(path: string, data: Object, function(err: Error, res: Object));
orchestratorInstance.delete(path: string, function(err: Error, res: Object));

// Example
orchestratorInstance.get(
     '/odata/Users/UiPath.Server.Configuration.OData.GetCurrentUser()',
     {},
     function (err, res) {
         if (err) {
             console.error(err.message);
         }
         console.log(JSON.stringify(res));
     }
);
```

