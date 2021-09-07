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

# Context

`api.getContext();`

Context gives you overall information about the widget, where it is located and rendered.

```
{
    userId: "123",
    organisationId: "223",
    mode: "edit",
    token: "adadadad",
    scopedData: {
        user: {
            id: "123",
            primaryEmail: "example@example.com"
        },
        organisation: {
            id: "223"
        }
    },
    context: {
        hostname: "app.happeo.com",
        href: "https://app.happeo.com/...",
        pathname: "/pages/..."
    },
    location: {
        channelId: "333",
        pageId: "111",
        pageGroupId: "223",
        localWidgetId: "3443"
    }
}
```
