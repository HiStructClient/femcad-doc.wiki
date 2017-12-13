# How to define input page and update values base on input

Once you get pretty much familiar with scripting and you can create numerous *.fcs files there is time to get your job working on HiStruct. This brings one new issue - how to allow user to change input variables and how to take them into account. This is a story how I managed to deal with this trouble.

## 1. Decide input variables

The first step I needed to do was to decide which variables are going to be input values - what can use on HiStruct change or define himself. If can be any value, list of items, action, string, etc. The complete list of input items (as we call it in FitInputItems.fcs) looks like this:
 
    InputItemList   
    InputItemInteger
    InputItemDouble 
    InputItemClass  
    InputItemArray  
    InputItemAction 
    InputItemComment
    InputItemString 

## 2. Define input variables

It is a common practice that input variables syntax starts with "in" and is located either in one common file that contains all inputs (which can therefore be extremely long and confusing) or in more files, always closest to the location of use (which makes clear usage but the inputs distribution is confusing too). I decided to define input variables in 5 main files that govern building parts. It could look like this:

    inSheetingTypeOfInput := 0             # 0 = myMaxSpan, 1 = mySheeting
    inMyMaxSpan    :=  ust.mOrFtFn(inMyMaxSpan_m, inMyMaxSpan_ft)
    inMyMaxSpan_m  := 2.00                    # unit m
    inMyMaxSpan_ft := 6.00                    # unit ft
    inPanelOrientation := 0                # vertical/horizontal

Note 1: The input is always value, therefore if you want to choose from a list, the input gives the array position.
Note 2: Input above is ready to serve both templates in metric or imperial unit. Therefore there is "mOrFt<i>Function</i>" that determines thich of the two is used.

## 3. FitInputItem

Basic, one and only, master class that is used to define input is **C:\GitHub\fcs-gsi\_Common\FcsEntity\FitInputItem.fcs**


## 4. Create input page in separate file

Separate file (usually) defines the input page on HiStruct. Basic item is a class:

### 4.1 Input Item Class

    InputPageSheeting := res.fit.InputItemClass{
        NameSpace    := NameSpace + "InputPageSheeting.",
        HumanName    := "Sheeting",
        ClassItems   := [
            InputVariants,
            PanelDefinition]


