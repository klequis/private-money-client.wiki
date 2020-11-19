# TextEdit

## Props

| Name        | Type     | Default        | Required | Return | Description                                                |
|-------------|----------|----------------|----------|--------|------------------------------------------------------------|
| disabled    | boolean  | false          | No       |        | Enable / disable the input element.                        |
| errorLevel  | object   | errorLevelNone | Yes      |        | See `globalConstants.errorLevels`.                         |
| maxWidth    | integer  |                | No       |        | NOT IMPLEMENTED!                                           |
| minChars    | integer  |                | No       |        | NOT IMPLEMENTED!                                           |
| name        | string   |                | Yes      |        | Value for input element's `name` property.                 |
| onBlur      | function |                | Yes      | event  | Function to be called for input elements `onBlur` event.   |
| onChange    | function |                | Yes      | event  | Function to be called for input elements `onChange` event. |
| placeholder | string   |                | No       |        | Value for input elements `placeholder` property.           |
