Most tasks in the initial process of the Analysis Processing are completed manually, which holds one of the greatest potentials for efficiency improving. This digitalization project, intents to remove unnecessary manual task that could be automatized by an workflow engine like Camunda. Furthermore, the current process produced unnecessary redundancy through storing most information paper-based and within the LIMS. Therefore, the presented process is intended to eliminate any paper and convert the LIMS into the single source of truth for the order processing and archiving. This produces the additional benefit of reduced spends for paper. The new process also introduces weak AI in order to relieve the physician’s workload for test result reviewing. The AI implementation is described in a dedicated section. The outlined pain points addressed by the new digitized process are summarized in the subsequent listing.

- Many manual tasks
- Redundant information through keeping information paper-based and in LIMS
- Sometimes long waiting time for reviewed test results when physician have heavy workloads

In the following table the manual tasks addressed by the new process are listed in the first column. In the second column, the improvement approach in the new process is assigned. 

|Manual Tasks|Solution Approach|
|---|---|
|Check if information is complete|No more required because of a new online form|
|Check if client is authorized for sample submission|when form is not complete, the order cannot be submitted|
|Check if Digi Lab Pro can perform test|Only authorized clients can be selected|
|Contact client for missing information|Only test types can be selected that Digi Lab Pro perform|
|Contact client for cancellation|The remaining manual checks (“is sample damaged?” and “is temperature not ok?”) can be marked in the LIMS. When one of both boxes is marked, the **client will automatically receive a cancellation e-mail** with the corresponded reason for the cancelation. **Decision tables** in the background handle the submitted information from the lab assistant about the sample.|
|||
|||
|||
|||




