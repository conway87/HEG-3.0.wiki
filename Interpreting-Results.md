<br>

As HEG steps through and executes each test, it will provide output like below:

<br>

![GUIExplained](https://github.com/user-attachments/assets/c85e8d69-81f9-4e05-9168-e336d57df46a)



Each of these 3 sections provide the main important pieces of information:

<br>

**Pink:** - < Mitre Tactic >: < Description of Tactic >

**Yellow:** - [_First Line_] Timestamp - Description of Technique. [_Second Line_] Timestamp - Complete. (Without this final timestamp it can be difficult to know when a particular process finished executing)

**Green:** - EventIDs that could be expected to see from this test. Of course, will be depending on system logging configurations.

<br>

## Events_Timeline.txt

The output is also written to a .txt file (in the logs directory) so that an analyst has the timeline of events to refer back to after the PowerShell window will have been closed.

![Events_TimeLine](https://github.com/user-attachments/assets/08c1f0dc-10f9-4f09-bbb4-88635d691cfc)

<br>

## Triaging the Event

HEG takes a copy of each relevant log channel that will have recorded logs during its execution and outputs each to .csv for easier handling. This allows an analyst to deep dive into the actual logs with Jupyter, Python, Excel etc

Checking the Events_Timeline file we can track down any of the tests, for this example we can choose 'Creating a scheduled task'

<br>

![Triage_ET](https://github.com/user-attachments/assets/e9d4e6f3-8330-46bc-bb96-7a5e99a45138)

<br>

We can open the security_Logs.csv and search for 4688, 4657 and 4698 events between 07:05:37pm and 07:05:41pm (below screenshot has been processed by HEG-AA)

<br>

![Analysed](https://github.com/user-attachments/assets/a6bf65cc-d003-4cee-be52-37934d3f842d)








