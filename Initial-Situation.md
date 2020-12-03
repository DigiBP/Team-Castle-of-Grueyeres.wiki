Questions?
•	How our process officially calls?
•	Do we mark when test is repeated?
In this section, the AS-IS process for the proceeding of incoming orders is described. The process starts with the receipt of an order and ends with the shipping of the test results and final bill. There are three underlying subprocesses that are depicted in figure 1.
 
Figure 1: Overview of main process for proceeding incoming orders.

In the following subsections, the subprocesses will be depicted and described.

Order/Sample Entry
The order entry process is triggered by an incoming order. As soon the paper-based order form with the corresponding sample is received, the lab assistant check if all relevant information is available. If the information is not complete, the lab assistant contacts the client and ask for the missing information. If any contact information is included in the order, the order will not be proceeded and the sample will be disposed. The missing information is added by the lab assistant into the physical form. Subsequently, the lab assistant perform the following checks:
•	Is the client authorized to submit any sample?
•	Can we perform the analysis?
•	Is the sample damaged?
•	Is the temperature ok?
Whenever one of these checks fails, the sample is disposed, and the client will be contacted about the cancellation of the order. If all checks pass, the order entry process can be proceeded further.
Finally, the completed form is stored in a physical folder, the sample is assigned and stored at the correspond lab, and the information on the form is tipped into the LIMS.
The order/sample process is depicted in figure 2.
 
Figure 2: Overview of subprocess ”order/sample entry”

Analyze Sample
The lab technician consults the LIMS for identify the next sample to proceed. Accordingly, he withdraws the correspond sample, which was stored by the lab assistant in the order entry process before. Then, the lab technician performs the desired test. The results are fillet out into the dedicated paper-based Test Report form. In this step, the lab technician also adds a standard recommendation that is based on recommendations of previous tests with identical results. If the result value has never been showed up before, the result form must be reviewed by a physician. In parallel, the sample can be stored again. In case, that the test result must not been reviewed by a physician, the Test Report must be scanned and attached to the correspond order in the LIMS. To finalize the subprocess, the lab assistant must mark the analysis as done. 
On the other hand, when the Test Report must be reviewed by a physician, the physician evaluates the results and decide whether the test must be repeated, or the results are valid. If the test must be repeated, the physician rejects the Test Report and marks the order accordingly in the LIMS. The order will then be added to the queue of open tests again, where the lab assistant will perceive it as a new test to perform. But, if the physician approves the Test Report, he signs the document and send it back to the lab technician, who then can proceed with the scanning of the Test Report and marking the order as done.
An overview of the subprocess is provided in figure 3.
  
Figure 3: Overview of subprocess "analyze sample”.

Fulfillment
After the analysis is done, the correspond invoice and the final Test Report for the client can be prepared. This is done by the Backoffice. The report consists of a copied version of the Test Report. The invoice is prepared manually. The correspond price of the result depends on predefined tariffs, which are defined for each test type. Finally, the two documents (report and bill) are sent to the customer by mail. Afterwards, the order can be marked as “invoiced“ in the LIMS. The subprocess and main process ends with this final task.
The fulfilment process is illustrated in figure 4.
 
Figure 4: Overview of subprocess "Fulfilment”.
