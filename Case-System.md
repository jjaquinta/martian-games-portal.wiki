The case system is used to process support requests. It is essentially a ticketing workflow system.

## Roles
There are three relevant privileged roles for the case system.
1. Admin - This is the only role that can actually make changes. Privileged Read + Write
1. Deputy - This role does secondary information gathering, assessment, and remediation suggestion. Privileged Read.
1. User - This role can create a case (plaintiff) or be assigned to a case (defendant). The do primary information gathering. Restricted Read.

## States
A case in the system flows through several states:
1. NEW - case being composed
1. PENDING - user has submitted case, awaiting acceptance by deputy
1. OPEN - a deputy has accepted the case
1. AWAITING - a deputy has collected information, and suggested remediation, awaiting judgement by admin
1. HOLD - case is awaiting more information
1. CLOSED - case has been closed, no further action.
1. APPROVED - case and remediation have been accepted and enacted

## Data Record
A case is represented with a primary data records, and several secondary record

### Case Record
* String URI - universal resource indicator, uniquely identifies the case
* String Game - which game the case is part of
* Time CreatedAt - time that the case was first created
* String CreatedBy- the login id of the person who created the case
* String PlaintiffLogin - the login id of the plaintiff
* String PlaintiffNickname - the nickname of the plaintiff at the time of assignment
* String DefendantLogin - the login id of the defendant
* String DefendantNickname - the nickname of the defendant at the time of assignment
* String Title - title of the case
* String Description - initial description of the case
* String State - current state of the case in the workflow
* List<Evidence> Evidence - list of evidence attached to the case
* List<Conversation> Conversation - list of the dialog between the parties in the case
* List<Action> Actions - list of actions proposed or enacted to remediate this case

### Evidence Record
This represents an item of evidence. It's a pointer to another record in the system.
* String Type - indicates the type of record this evidence points to
* String Reference - the unique key to identify this record
* String Annotation - contextual information about this record
* Time AddedAt - when the record was added to the case
* String AddedByLogin - the login ID of the person adding the record
* String AddedByNickname - the nickname at the time of the person adding the record

### Conversation Record
* Time AddedAt - when this response was added
* String AddedByLogin - the login ID of the person adding the response
* String AddedByNickname - the nickname at the time of the person adding the response
* String Text - what they had to say
* boolean PublicPlaintiff - true if this response can be seen by the plaintiff
* boolean PublicDefendant - true if this response can be seen by the defendant

### Action Record
* Time AddedAt - time this action was suggested
* String AddedByLogin - login id of who suggested this action
* String AddedByNickname - nickname at the time of who suggested this action
* String ActionType - type of the action
* String ActionSubType - sub type of the action
* String Detail - specific information to carry out the action
* String mState - if the action is pending, rejected or approved
* Time ActionedAt - when the action was enacted
* String ActionedByLogin - login ID of the person enacting the action
* String ActionedByNickname - nickname at the time of the person enacting the action

## State Diagram

| State    | Transition 1 | Transition 2 | Transition 3 |
| -------- | ------- | ------- | ------- |
| NEW      | Plaintiff -> Submit -> PENDING | Plaintiff -> Cancel -> CLOSED | |
| PENDING  | Deputy -> Claim -> OPEN | Deputy -> Cancel -> CLOSED | |
| OPEN     | Deputy -> Ready -> AWAITING | Deputy -> Cancel -> CLOSED | |
| AWAITING | Admin -> Approve -> APPROVED | Admin -> Cancel -> CLOSED | Admin -> Hold -> HOLD |
| HOLD     | Deputy -> Activate -> OPEN | Deputy -> Cancel -> CLOSED |
| CLOSED   | Deputy -> Reopen -> OPEN | |
| APPROVED | Deputy -> Reopen -> OPEN | |


