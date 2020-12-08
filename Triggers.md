# Triggers

Triggers are used to control particular action and initiate another action if necessary. The aim of this is to not allow unreasonable input, for example, by controlling related input values. Each trigger has got certain condition which evokes or not certain action. The trigger is performed when the Condition has value False.
    
    <pre> trigger_constraint := {
        Variable := <i>variable to be affected</i>,
        VariableScope := "global" / "local" / "fromconstraint",   # optional parameter, defines whether the variable is local or global
        Condition := <i>bool</i>,
        Init := <i>variable to be initialized</i>,
        Explanation := <i>text displayed</i>
        }


Triggers can be combined and merged, we can thus activate more triggers at one user action. Here's an axemple of InputItemAction button with set of triggers:
    
    GoClimbing := res.fit.InputItemAction{
       NameSpace            := NameSpace + "GoClimbing.",
       Description          := "",
       HmtlContent          := " Go climbing! ",
       EditabilityCondition := True,
       CssStyleClass        := "fcs-parameterItem-inMenuButton",
       ActionName           := "building.activities.GoClimbing_Trigger",
       ValidationTrigger    := "building.activities.GoClimbing_Trigger" }

    GoClimbing_Trigger := {
       Constraints := 
          [ [
             TakeRopeConstraint,
             TakeHelmetConstraint,
             ForcePartnerToGoConstraint,
          ] ] + 
          [ [
             Action.DriveToTheRocks{TakenEquipmentClass}
          ] ]
    }


Notice that constraints are divided to 2 groups, at first, group 1 is solved, then values from first group are used in calculation of second group.
If you want HiStruct to activate constraints one-by-one (so the constraint value is calculated depending on the previous constraint), leave all the constraints in one array:

    MakeDinner_Trigger := {
       Constraints := [
             PrepareDishesBasedOnNumberOfPeople,
             AskHowHungryTheyAre,
             CookTheDinnerBasedOnNumberOfPeopleAndHungerMagnitude,
       ]
    }

**Note:**
* if the trigger is linked to an input item (integer, double, string, ..), the user input is applied before evaluation of constraints
* constraints can modify only values referenced by any input item. If you need to update any other value you need to create a hidden input item for it