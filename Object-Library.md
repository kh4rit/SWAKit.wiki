# List of objects

* [WebObject](#webobject)
* [Action](#action)
* Form
* Button
* Field

# WebObject

Basic parent object for all web objects (like form of button).


# Action

This object represent all actions, that will be used to change any information in your app.

## Connected items

- `enum ActionType`

    Current Action Types (likely to change):
    * `submit`
    * `jsAction`
    * `httpTransition`
    * `ajax`