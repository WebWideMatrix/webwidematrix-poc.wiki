
## Background
* Training Courses for Resident Hackers are composed of a set of rules, which basically say:

    * For building of content-type X
    * Extract data to be used as action parameters
    * Invoke some action Y for processing X
    * Extract data from the action result
    * Use this data to either:
        * create a new building at some floor & location
        * update some existing building
* So each rule basically has the logic for applying a single action to some building & handling the action result

* When the Resident Hackers apply these rules, they basically create a processing pipeline, where the intermediate stages are stored as buildings in different floors/content-types

* In practice, we see that sometimes a pipeline stage would require multiple actions, that all need to be applied to the buildings in that stage, that all have the same content-type

* Note that we're not talking about the case where there is a dependency between these actions, in which case the actions input isn't the same content-type

    * I.e., the output of action A is required as input for action B

* It doesn't make sense to create a rule whose invoked action will do multiple things instead of just one, because it will be less flexible & more difficult to reason with & maintain

## Introducing Composite Rules
* The processing framework should have a new kind of rule which is composed from other rules
* Instead of specifying an actual action to be invoked, the composite rule will specify:
    * A list of other rules
    * A logic of combining the results from the other rules
    * How to handle the combined result (e.g., what building to create or update & where)
* The composite rule execution will:
    * run the list of rules in parallel, but  inform them to avoid handling their results
    * wait for all rules to complete
    * obtain the results from all rules
    * apply the logic for combining the results of all rules
    * apply the logic for handling the combined result
