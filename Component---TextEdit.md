# TextEdit

## Props

| Name | Type | Default | Required | Return | Description |
|-|-|-|-|-|-|
| disabled | boolean | false | No |  | Enable / disable the input element. |
| errorLevel | object | errorLevelNone | Yes |  | See `globalConstants.errorLevels`. |
| labelText | string |  | No |  | Value for label. If null, '' or undefined the label will not be rendered. |
| maxWidth | integer |  | No |  | NOT IMPLEMENTED! |
| minChars | integer |  | No |  | NOT IMPLEMENTED! |
| name | string |  | Yes |  | Value for input element's `name` property. |
| onBlur | function |  | Yes | event | Function to be called for input element's `onBlur` event. |
| onChange | function |  | Yes | event | Function to be called for input element's `onChange` event. |
| placeholder | string |  | No |  | Value for input element's `placeholder` property. |
| value | string \|\| number |  | Yes |  | Value for input element's `value` property. |