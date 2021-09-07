# Initialisation

`const api = await widgetSDK.api.init("uniqueId");`

Initialises the SDK. Requires string `uniqueId` as the parameter. Note that the uniqueId is generated on every component render, however the it is formatted as [widgetId]_[randomString] where the [widgetId] is always consistent.

# Get interacting user

`api.getCurrentUser();`

Returns the full current user who is viewing this widget. This includes user data and organisation data. Important, object keys may be `null` so remember to do falsy checks.

```
{
  id: string,
  name: {
    givenName: string,
    familyName: string,
    fullName: string
  },
  thumbnailPhotoUrl: string,
  primaryEmail: string,
  organizations: [{
    primary: boolean,
    department: string,
    costCenter: string,
    title: string,
  }],
  addresses: [{
    formatted: string,
    type: string
  }],
  phones: [{
    value: string,
    type: string
  }],
  birthday: {
    millis: number,
    isoString: string
  },
  organisation: {
    id: string,
    name: string,
    primaryDomain: string,
    logo: string,
    primaryColor: string,
    secondaryColor: string,
  }
}
```