# Wegas data
Only data stored in the relational database is described for now.

## All tables
### i18n
* translatablecontent
* translatablecontent_translations

### users, accounts, security
* abstractaccount
* accountdetails
* permission
* roles
* shadow
* token
* users
* users_roles

### game
* game
* gamemodel
* gamemodelcontent
* gamemodellanguage
* gameteams
* player
* team
* gameadmin
 
### variable
* listdescriptor
* listdescriptor_allowedtypes
* listinstance
* variabledescriptor
* variableinstance
 
### variable - scope
* abstractscope
 
### variable - primitive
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
 
### variable - event
* event
* eventinboxdescriptor
* eventinboxinstance
 
### variable - state machine
* abstractstatemachinedescriptor
* dialoguedescriptor
* fsm_state
* fsmdescriptor
* fsminstance
* transition
* transitiondependency
* transitionhistory
* triggerdescriptor
 
### variable - mcq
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
 
### variable - messaging
* attachment
* inboxdescriptor
* inboxinstance
* message
 
### variable - survey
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
 
### variable - reviewing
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
 
### variable - resource management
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
 
### liquibase
* databasechangelog
* databasechangeloglock
 
### sequence
* sequence

## All sequences
* seq_gen_sequence
* mcqvarinstrep_seq



