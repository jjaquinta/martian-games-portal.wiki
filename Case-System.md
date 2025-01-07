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
* String mType;
* String mReference;
* String mAnnotation;
* long mAddedAt;
* String mAddedByLogin;
* String mAddedByNickname;

### Conversation Record
* long mAddedAt;
* String mAddedByLogin;
* String mAddedByNickname;
* String mText;
* boolean mPublic;

### Action Record
* long mAddedAt;
* String mAddedByLogin;
* String mAddedByNickname;
* String mActionType;
* String mActionSubType;
* String mDetail;
* String mState;
* long mActionedAt;
* String mActionedByLogin;
* String mActionedByNickname;

