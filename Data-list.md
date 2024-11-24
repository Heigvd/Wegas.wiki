# Wegas data

Only data stored in the relational database is described for now.

## All tables

<details open>
  <summary>i18n</summary>

* translatablecontent
* translatablecontent_translations

</details>


<details open>
  <summary>users, accounts, security</summary>

* abstractaccount
* accountdetails
* permission
* roles
* shadow
* token
* users
* users_roles

</details>

<details open>
  <summary>game</summary>

* game
* gamemodel
* gamemodelcontent
* gamemodellanguage
* gameteams
* player
* team
* gameadmin

</details>

<details open>
  <summary>variable</summary>

* variabledescriptor
* variableinstance

</details>

<details open>
  <summary>variable - scope</summary>

* abstractscope

</details>

<details open>
  <summary>variable - folder</summary>

* listdescriptor
* listdescriptor_allowedtypes
* listinstance

</details>

<details open>
  <summary>variable - primitive</summary>

* achievementdescriptor
* achievementinstance
* booleandescriptor
* booleaninstance
* enumitem
* numberdescriptor
* numberinstance
* numberinstance_history
* objectdescriptor
* objectdescriptor_properties
* objectinstance
* objectinstance_properties
* statictextdescriptor
* statictextinstance
* stringdescriptor
* stringinstance
* textdescriptor
* textinstance

</details>

<details open>
  <summary>variable - event</summary>

* event
* eventinboxdescriptor
* eventinboxinstance

</details>

<details open>
  <summary>variable - state machine</summary>

* abstractstatemachinedescriptor
* dialoguedescriptor
* fsm_state
* fsmdescriptor
* fsminstance
* transition
* transitiondependency
* transitionhistory
* triggerdescriptor

</details>

<details open>
  <summary>variable - mcq</summary>

* choicedescriptor
* choiceinstance
* questiondescriptor
* questiondescriptor_pictures
* questioninstance
* mcqreply
* mcqresult
* result_files
* ? not found in tables MCQSingleResultChoiceDescriptor ?
* whquestiondescriptor
* whquestioninstance

</details>

<details open>
  <summary>variable - messaging</summary>

* attachment
* inboxdescriptor
* inboxinstance
* message

</details>

<details open>
  <summary>variable - survey</summary>

* surveychoicesdescriptor
* surveydescriptor
* surveydescriptor_token
* surveyinputdescriptor
* surveyinputinstance
* surveyinstance
* surveynumberdescriptor
* surveysectiondescriptor
* surveysectioninstance
* surveytextdescriptor

</details>

<details open>
  <summary>variable - reviewing</summary>

* categorizedevaluationdescriptor
* categorizedevaluationinstance
* evaluationdescriptor
* evaluationdescriptorcontainer
* evaluationinstance
* gradedescriptor
* gradeinstance
* textevaluationdescriptor
* textevaluationinstance
* peerreviewdescriptor
* peerreviewinstance
* review

</details>

<details open>
  <summary>variable - resource management</summary>

* activity
* assignment
* burndowndescriptor
* burndowninstance
* iteration
* iteration_taskinstance
* iterationevent
* iterationperiod
* occupation
* resourcedescriptor
* resourcedescriptor_properties
* resourceinstance
* resourceinstance_properties
* taskdescriptor
* taskdescriptor_properties
* taskdescriptor_taskdescriptor
* taskinstance
* taskinstance_plannification
* taskinstance_properties
* wrequirement

</details>

<details open>
  <summary>liquibase</summary>

* databasechangelog
* databasechangeloglock

</details>

<details open>
  <summary>sequence</summary>

* sequence

</details>

## All sequences

* seq_gen_sequence
* mcqvarinstrep_seq



