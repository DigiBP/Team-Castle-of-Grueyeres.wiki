In this section, the process for a general sample analysis in the initial state is described. The process starts with the receipt of an order and ends with the shipping of the test report and final bill. It consists of three underlying sub processes that are illustrated in figure 1.

![image](https://user-images.githubusercontent.com/73242875/101206283-35fd6200-366f-11eb-9ae7-e7d40427cbb9.png)

_Figure 1: Overview of the main process Analysis Processing process._

## Order Entry

The order entry process is triggered by an incoming order. As soon as the paper-based order form with the corresponding sample is received, the lab assistant checks if all relevant information is available. If the information is not complete, the lab assistant contacts the client and ask for the missing information. The missing information is added by the lab assistant into the physical form. If contact information is not included in the order, the order will not be processed.
When all relevant information is available, the lab assistant performs the subsequent checks:

- Is the client authorized to submit any sample?
- Can we perform the analysis?
- Is the sample damaged?
- Is the temperature ok?

Whenever one of these checks fails, the sample is disposed, and the client will be contacted about the cancellation of the order. If all checks pass, the order entry process can be processed further.
Finally, the completed form is stored in a physical folder, the sample is assigned and stored at the correspond lab, and the information on the form is tipped into the LIMS.

The order entry process is depicted in figure 2.

![image](https://user-images.githubusercontent.com/73242875/101206873-10248d00-3670-11eb-9d0b-79eb5d676163.png)

_Figure 2: Overview of the order entry process._

## Sample Analysis

The lab technician consults the LIMS for identify the next sample to process. Accordingly, he withdraws the correspond sample, which was stored by the lab assistant in the order entry process before. Then, the lab technician performs the desired test. The results are fillet out into the dedicated paper-based Test Report form. Afterwards, the sample can be stored again. The Test Report must be reviewed and signed by a physician. When the lab assistant received back the Test Report, he has to scan and upload the finalized form to the correspond order in the LIMS. To complete the sub process, the lab assistant must mark the analysis as done. If the physician does not approve the Test Report, the physician contacts the lab assistant for repeating the test. 

An overview of the sample analysis process is provided in figure 3.

![image](https://user-images.githubusercontent.com/73242875/101207220-9b9e1e00-3670-11eb-9534-f0bae56f83d9.png)

_Figure 3: Overview of Analysis sample process._

## Billing

After the analysis is done, the correspond invoice and the final Test Report for the client can be prepared. This is done by the Backoffice. The report consists of a copied version of the Test Report. The invoice is prepared manually. The correspond price of the result depends on predefined tariffs, which are defined for each test type. Finally, the two documents (report and bill) are sent to the customer by mail. Afterwards, the order can be marked as “invoiced“ in the LIMS. The sub process and main process ends with this final task.

The fulfillment process is illustrated in figure 4.

![image](https://user-images.githubusercontent.com/73242875/101207366-d2743400-3670-11eb-9bf3-1007b3b2349f.png)

_Figure 4: Overview of billing process._

