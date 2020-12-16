## Digitalized Tasks

Most tasks in the initial process of the Analysis Processing are completed manually, which holds one of the greatest potentials for efficiency improving. This digitalization project, intents to remove unnecessary manual tasks that could be automatized by a workflow engine like Camunda. Furthermore, the current process produced unnecessary redundancy through storing most information paper-based and within the LIMS. Therefore, the implemented process is intended to eliminate any paper and convert the LIMS into the single source of truth for the order processing and archiving. This produces the additional benefit of reduced spends for paper. The new process also introduces weak AI in order to relieve the physician’s workload for test result reviewing. The AI implementation is described in a dedicated section. The outlined pain points addressed by the new digitized process are summarized in the subsequent listing.

- Many manual tasks
- Redundant information through keeping information paper-based and in LIMS
- Sometimes long waiting time for reviewed test results when physician have heavy workloads

In the following table the manual tasks addressed by the new process are listed in the first column. In the second column, the improvement approach in the new process is assigned. 

|Manual Tasks|Solution Approach|
|---|---|
|Check if information is complete|No more required because of a new online form.|
|Check if client is authorized for sample submission|When form is not complete, the order cannot be submitted.|
|Check if Digi Lab Pro can perform test|Only authorized clients can be selected.|
|Contact client for missing information|Only test types can be selected that Digi Lab Pro perform.|
|Contact client for cancellation|The remaining manual checks (“is sample damaged?” and “is temperature not ok?”) can <br> be marked in the LIMS. When one of both boxes is marked, the **client will automatically <br> receive a cancellation e-mail** with the corresponded reason for the cancellation. <br> **Decision tables** in the background handle the submitted information from the lab assistant about the sample.|
|Entering order information into LIMS|Because the **information** is already received online and stored **automatically in the LIMS**, these tasks are no more required.|
|Storing paper-based orders|Because the **information** is already received online and stored **automatically in the LIMS**, these tasks are no more required.|
|Fill out test report form|The lab assistant **has only to introduce the test results into LIMS**. All previous <br> information is already pre-fillet out.|
|Sending test report form to physician|The lab assistant can **directly submit the test report to the LIMS**. The physician will see <br> the test report in the task list.|
|Sending test report back to lab assistant|The physician can submit his **approving directly to the LIMS**. The lab assistant will see <br> the reviewed test report in the task list.|
|Contact lab assistant for repeating test|If a test report is rejected, the **order status will return to “in analysis”**, so the lab assistant recognize that the test has to be repeated.|
|Scan and upload test report |No longer required, because all information is **already in the LIMS**.|
|Billing Process|When the order is marked as done, the test report and billing information is **sent automatically to the client via e-mail**.|
|Calculating price|Is handled by **Decision tables** in the background.|

The automated email sendings (for Confirmation, Cancellation, Billing) were implemetend with the auotmation platform tool "Integromat".

A further benefit of the newly digitalized process is that the customer is kept informed through a link where he can follow the status of the order.
After implementing the new process, only the following manual tasks remain:

- Check sample received
- Store and withdraw sample
- Perform test
- Approve test report

To simplify the processing of incomming samples, we are sending a QR Code to the client which can be attached to the sample.
If the QR Code is scanned by the technician, the detail page of the respective order will be shown and the technician can easily capture the sample.

## Description of the recommendation engine
In order to reduce the workload of the physician, Digi Lab Pro comes with a recommendation engine.
This engine provides potential recommendation for the customer, based on previous analyses and recommendations.
Therefore, it also continuously learns as you conduct more analyses.

The algorithm itself is pretty simple:
1. Identify and remove outliers based on the [Chauvenet's criterion](https://en.wikipedia.org/wiki/Chauvenet%27s_criterion)
2. It identifies the nearest value from the past to the current value
3. The recommendation of the past value and the count of all data points for this recommendation are returned

The count of past data points for one recommendation and the severity of misclassification for the patient are used to assess if there is still a review of a physician required.
This assessment can be fine tuned in the decision table "verify_analysis.dmn".


