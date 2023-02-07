State machine based direct edit scripting

[Examples](https://github.com/HiStructClient/femcad-doc/wiki/Direct-edit-script-examples)

## Instructions
  1. Add button on input page for starting the script.
     ```
     res.fit.InputItemAction {
        HtmlContent = "dimension tool",
        ValidationTrigger = "dimensionToolActionScriptDone(%userInput)",
        Behavior = "direct-edit-script:dimensionToolActionScriptDefinition",
     }
     ```
  1. Add path to validation trigger that reffers to a function that takes one parameter. Put `%userInput` placeholder as an argument. It will be replaced with the object containing input from the user when the state machine reaches its final state (e.g. positions of pointer clicks). The exact format of the user input object is derived from the state machine definition.
  1. Add the behavior property with the prefix: `direct-edit-script:` following the path to the object representing direct edit script definition.
  1. Add object containing direct edit script definition (state machine)
  1. Add parametrized validation trigger
     
     ```
     dimensionToolActionScriptDone = userInput => site.construct.geometryVolumes.inputs[0].dimensionToolActionScriptTriggerFn(userInput)
     ...
     dimensionToolActionScriptTriggerFn := userInput => {
         Constraints = [
           {
               Variable = "site.construct.geometryVolumes.inputs[0].dimensionToolPoints",
               Condition = False,
               Init = [ userInput.parameters.firstPoint, userInput.parameters.secondPoint, userInput.parameters.thirdPoint ],
               Explanation = "dimension tool done",
           }
         ]
      }
     ```

  1. Add input variable for storing user input
      
     ```
     dimensionToolPoints := []
     ...
     res.fit.InputItemArray {
         Identifier = "dimensionToolPoints",
         InputTypes = [
             res.fit.InputItemArray {
                 InputTypes = [ res.fit.InputItemDouble ],
             },
         ],
     },
     ```

## Definition of state machine

```lua
{
  id = "script-name"
  formatVersion = "0.1",
  stateMachine = {
    data = {
      parameters = {}
    },
    states = [],
    transitions = [],
    initState = "0",
    finalStates: []
  }
}
```

## Visuals
## Transitions

