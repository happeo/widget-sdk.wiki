With the declareSettings endpoint, you can declare new items to the Happeo pages UI.

# Widget setting types

Possible setting types are:
"checkbox", "color", "dropdown", "help-link", "number", "text", "toggle", "upload", "url".

## Checkbox

type: `checkbox`

Presents a checkbox to the user. Checkbox requires either string "TRUE" or string "FALSE" and not proper booleans.

Example:

```
{
  placeholder: "Checkedi",
  key: "myKey",
  value: "FALSE",
  type: "checkbox",
}
```

![checkbox](https://github.com/happeo/widgets-sdk/blob/main/documentation/images/checkbox.png?raw=true)

## Color

type: `color`

Presents a color picker for the user.

Example:

```
{
    placeholder: "picker",
    key: "myColor",
    type: "color",
  }
```

![color](https://github.com/happeo/widgets-sdk/blob/main/documentation/images/color.png?raw=true)


## Dropdown

type: `dropdown`

Presents a dropdown to the user. Requires key `options` with `label` and `value`.
Example:

```
{
    placeholder: "Dropdown",
    key: "myDropdown",
    options: [
        {
            label: "Select 123",
            value: 123
        }
    ],
    type: "dropdown",
  }
```

![dropdown](https://github.com/happeo/widgets-sdk/blob/main/documentation/images/dropdown.png?raw=true)

## Help link
type: `help-link`

Displays a help link to the user. Link opens in a new tab.

Example:

```
{
  placeholder: "Get more info about",
  key: "myLink",
  value: "https://www.happeo.com",
  type: "help-link",
}
```

![help url](https://github.com/happeo/widgets-sdk/blob/main/documentation/images/help-link.png?raw=true)

## Number

type `number`

Displays a number selector to the user. Can include `minValue` and `maxValue`.

Example:

```
{
  placeholder: "Add number",
  key: "myNumber",
  value: 1,
  minValue: 0,
  maxValue: 10,
  type: "number",
}
```

![number](https://github.com/happeo/widgets-sdk/blob/main/documentation/images/number.png?raw=true)

## Text

type `text`

Displays a simple text field to the user.

Example:

```
{
  placeholder: "Textbox",
  key: "myText",
  value: "",
  type: "text",
}
```

![text](https://github.com/happeo/widgets-sdk/blob/main/documentation/images/text.png?raw=true)

## Toggle

type `toggle`

Displays radio buttons to the user. Requires key `options` with `label` and `value`.
Example:

```
{
    placeholder: "Toggle",
    key: "myToggle",
    options: [
        {
            label: "Select 123",
            value: 123
        }
    ],
    type: "toggle",
  }
```

![toggle](https://github.com/happeo/widgets-sdk/blob/main/documentation/images/toggle.png?raw=true)

## Upload

type `upload`

Displays an image upload for the user. Can be used with prop `enableCropping` -boolean and `croppingConfig` -object.

```
{
    placeholder: "add image",
    value: "",
    type: "upload",
    enableCropping: true,
    croppingConfig: {
        width: 1234,
        height: 234
    }
  }
```

![upload](https://github.com/happeo/widgets-sdk/blob/main/documentation/images/upload.png?raw=true)

## Url

type: `url`

Displays a url field to the user.

![url](https://github.com/happeo/widgets-sdk/blob/main/documentation/images/url.png?raw=true)

Example:

```
{
  placeholder: "Url field",
  key: "myUrl",
  value: "https://",
  type: "url",
}
```