# Triggers

Triggers are used to control particular action and initiate another action if necessary. The aim of this is to not allow unreasonable input, for example, by controlling related input values. Each trigger has got certain condition which evokes or not certain action.
    
<pre> trigger := {
    Variable := <i>variable to be affected</i>,
    Condition := <i>bool</i>,
    Init := <i>variable to be initialized</i>,
    Explanation := <i>text displayed</i>
    }

Triggers can be combined and merged, we can thus activate more triggers at one user action. Here's an axemple of InputItemAction button with set of triggers:


    DesignAll := res.fit.InputItemAction{
       NameSpace            := NameSpace + "GoCliming.",
       Description          := "",
       HmtlContent          := "<b> Go climbing! </b>",
       EditabilityCondition := True,
       CssStyleClass        := "fcs-parameterItem-inMenuButton",
       ActionName           := "building.activities.GoClimbing_Trigger",
       ValidationTrigger    := "building.activities.GoClimbing_Trigger" }

    SetCheckItems_Trigger := {
       Constraints := [
          [
             TakeEquipment.Rope,
             TakeEquipment.Helmet,
             PursueClass.ForcePartnerToGo,
          ] + 
          [
             Action.DriveToTheRocks
          ]
       ]
    }
