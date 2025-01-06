# How to import a YUI scenario to create a new React scenario

1. Export the YUI scenario
1. In gamemodel.json, change the uiversion 1 → 2
1. In gamemodel.json, change the "desactivate" → "deactivate"
1. In gamemodel.json, fix null values
 * "comments" : null → "comments" : ""
 * "addShortcut": null → "addShortcut" : ""
 * "label" : null → "label" : ""
 * "status" : null → "status" : ""
 * "sortable" : null → "sortable" : ""
 * "translation" : null → "translation" : ""
 * "ignorationImpact" : null → "ignorationImpact" : {
              "@class" : "Script",
              "content" : "",
              "language" : "JavaScript"
            }

 * "impact" : null → "impact" : {
              "@class" : "Script",
              "content" : "",
              "language" : "JavaScript"
            }

 * "preStateImpact" : null → "preStateImpact" : {
              "@class" : "Script",
              "content" : "",
              "language" : "JavaScript"
            }

 * "triggerEvent" : null → "triggerEvent" : {
              "@class" : "Script",
              "content" : "",
              "language" : "JavaScript"
            }

 * "triggerCondition" : null → "triggerCondition" : {
              "@class" : "Script",
              "content" : "",
              "language" : "JavaScript"
            }

 * "onEnterEvent" : null → "onEnterEvent" : {
              "@class" : "Script",
              "content" : "",
              "language" : "JavaScript"
            }

 * "postTriggerEvent" : null → "postTriggerEvent" : {
              "@class" : "Script",
              "content" : "",
              "language" : "JavaScript"
            }
5. It is possible to rename the refId so that they do not overlap with the YUI ones (not strictly useful)
1. Create a new empty React scenario
1. Update from ZIP with the modified gamemodel.json
1. The scripts can need some changes (typically custom forms, dashboard, impacts)
1. The layout must be created from scratch





***

Note : 
The following null are OK.

* version

* GameModel basedOnId
* GameModel comments
* GameModel createdById
* GameModel createdByName
* GameModel description
* GameModel logId

* ChoiceDescriptor defaultInstance currentResultName
* ChoiceDescriptor maxReplies
* EventInboxDescriptor defaultInstance lastEventRefId
* GradeDescriptor maxValue
* GradeDescriptor minValue
* NumberDescriptor maxValue
* NumberDescriptor minValue
* SingleResultChoiceDescriptor defaultInstance currentResultName
* SingleResultChoiceDescriptor maxReplies
* StringDescriptor validationPattern
* TextDescriptor defaultInstance trValue
* WhQuestionDescriptor defaultInstance feedback


