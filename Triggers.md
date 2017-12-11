# Triggers

Triggers are used to control particular action and initiate another action if necessary. The aim of this is to not allow unreasonable input, for example, by controlling related input values. Each trigger has got certain condition which evokes or not certain action.
    
<pre> trigger := {
    Variable := <i>variable to be affected</i>,
    Condition := <i>bool</i>,
    Init := <i>variable to be initialized</i>,
    Explanation := <i>text displayed</i>
    }