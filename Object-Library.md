# Classes

* [WebObject](#webobject)
* [Action](#action)
* Form
* Button
* Field

## WebObject

Basic parent object for all web objects (like form or button).


## Action

This object represent all actions, that will be used to change any information in your app.

### Status

**High**. Likely to be in SWAKit.

### Connected items

- `enum ActionType`

    Current Action Types (likely to change):
    * `submit`
    * `jsAction`
    * `httpTransition`
    * `ajax`

- `class Button`

    Actions are usually connected to buttons with Button.action property.