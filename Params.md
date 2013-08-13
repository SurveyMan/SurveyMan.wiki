This is the documentation for [params.properties] (https://github.com/etosch/SurveyMan/blob/master/params.properties).

____

| Parameter name | Unit (Type) | Notes 
| --- | --- | ---
| title | String | The title to appear advertised on the survey service (currently just Mturk)
| description | String |  The description appears in the body of the ad 
| keywords | String | Comma-separated string for searching the service 
| reward | Double | The amount to pay for a HIT. The minimum is $0.01 
| assignmentduration | Long | The number of seconds allowed to complete the assignment 
| autoapprovaldelay | Long | The number of seconds before auto-approval; this operates independently of the QC 
| hitlifetime | Long | The number of seconds from the current calendar time before the HIT expires 
| numparticipants | Integer | The total number of participates/unique surveys 
| splashpage | String or URL | The text or the url of the text to be displayed when previewing a HIT. <br> Text provided as HTML can also be displayed.
| sandbox | boolean | Indicates whether the survey should be run in a test environment or live.
| canskip | boolean | Indicates whether the use can move freely between the questions or if the user must answer each as seen. If canskip is true, the user may choose to move around the survey, but only sees the submit button on the last question. If canskip is false, the user has the option of submitting at any point.