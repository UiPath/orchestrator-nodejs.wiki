# `Orchestrator` class

### Constructor

```
var orchestratorInstance = new Orchestrator({
    tenancyName: string (optional),
    usernameOrEmailAddress: string (required),
    password: string (required),
    hostname: string (required),
    isSecure: boolean (optional, default=true),
    port: integer (optional, [1..65535], default={443,80} depending on isSecure)
    invalidCertificate: boolean (optional, default=false)
    connectionPool: number (optional, 0=unlimited, default=1)
});
```

### `switchOrganizationUnitId` method

```
orchestratorInstance.switchOrganizationUnitId(organizationUnitId: number);
```
