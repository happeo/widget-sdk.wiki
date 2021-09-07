With the declareSettings endpoint, you can declare new items to the Happeo pages UI.

# Widget setting types

Possible setting types are:
"checkbox", "color", "dropdown", "help-link", "number", "paragraph", "text", "toggle", "upload", "url".

## Checkbox

type: `checkbox`

Presents a checkbox to the user. Checkbox requires either string "TRUE" or string "FALSE" and not proper booleans.

![checkbox](https://github.com/happeo/widgets-sdk/blob/main/documentation/images/checkbox.png?raw=true)

## Color

type: `color`

Presents a color picker for the user.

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

![help url](https://github.com/happeo/widgets-sdk/blob/main/documentation/images/help-link.png?raw=true)

## Number

type `number`

Displays a number selector to the user. Can include `minValue` and `maxValue`.

![number](https://github.com/happeo/widgets-sdk/blob/main/documentation/images/number.png?raw=true)

## Paragraph

type `paragraph`

Displays a paragraph type picker to the user. **Note this is not a text field**, but a selector to select either "h1", "h2", "h3", "p".

## Text

type `text`

Displays a simple text field to the user.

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
    ...configItem,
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