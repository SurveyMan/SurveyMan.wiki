This is the documentation for [params.properties] (https://github.com/etosch/SurveyMan/blob/master/params.properties). The table below lists parameter names, units, and suggested settings. 

Parameter name | Unit (Type) | Notes 
title | String | The title to appear advertised on the survey service (currently just Mturk)

| description | String |  The description appears in the body of the ad |
| keywords | String | Comma-separated string for searching the service |
| reward | Double | The amount to pay for a HIT. The minimum is $0.01 |
| assignmentduration | Long | The number of seconds allowed to complete the assignment | 
| autoapprovaldelay | Long | The number of seconds before auto-approval; this operates independently of the QC |
| hitlifetime | Long | The number of seconds from the current calendar time before the HIT expires |
| numparticipants | Integer | The total number of participates/unique surveys |