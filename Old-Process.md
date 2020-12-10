In this section, the old process for the analysis processing is described. The process starts with the receipt of an order and ends with the shipping of the test report and final bill. It consists of three underlying sub processes that are illustrated in figure 1.

![main process_AS-IS](https://user-images.githubusercontent.com/73242875/101403576-b9b88800-38d5-11eb-8f74-29d312d5825e.png)

_Figure 1: Overview of the main process with its three sub-processes._

## Order Entry

The order entry process is triggered by an incoming order. As soon as the paper-based order form with the corresponding sample is received, the lab assistant checks if all relevant information is available. If the information is not complete, the lab assistant contacts the client and asks for the missing information. The missing information is added by the lab assistant into the physical form. If the contact information is not included in the order, the order will not be processed.
When all relevant information is available, the lab assistant performs the subsequent checks:

- Is the client authorized to submit any sample?
- Can we perform the analysis?
- Is the sample damaged?
- Is the temperature indicator ok?

Whenever one of these checks fails, the sample is disposed, and the client will be contacted about the cancellation of the order. If all checks pass, the order entry process can be processed further.
Finally, the completed form is stored in a physical folder, the sample is assigned and stored at the corresponding lab, and the information on the form is tipped into the LIMS.

The order entry process is depicted in figure 2.

![order_sample Entry_AS-IS](https://user-images.githubusercontent.com/73242875/101403689-dfde2800-38d5-11eb-8d1d-154be48801d8.png)


_Figure 2: Overview of the order entry process._

## Sample Analysis

The lab technician consults the LIMS for identifing the next sample for processing. Accordingly, he withdraws the corresponding sample, which was stored by the lab assistant in the order entry process before. Then, the lab technician performs the desired test. The results are filled out into the dedicated paper-based test report. Afterwards, the sample can be stored again. The test report must be reviewed and signed by a physician. When the lab assistant receives back the test report, he has to scan and upload the finalized form to the correspond order in the LIMS. To complete the sub process, the lab assistant must mark the analysis as done. If the physician does not approve the Test Report, the physician contacts the lab assistant for repeating the test. 

An overview of the sample analysis process is provided in figure 3.

![analyse_sample_AS-IS](https://user-images.githubusercontent.com/73242875/101403877-2469c380-38d6-11eb-8b9b-d130f52ce02e.png)

_Figure 3: Overview of the analysis sample process._

## Billing

After finishing the analysis, the corresponding invoice and the final test report for the client can be prepared. This is done by the backoffice. The report consists of a copied version of the test report. The invoice is prepared manually. The corresponding price of the result depends on predefined tariffs, which are defined for each test type. Finally, the two documents (report and bill) are sent to the customer by mail. Afterwards, the order can be marked as “invoiced“ in the LIMS. The sub process and main process ends with this final task.

The fulfillment process is illustrated in figure 4.

![fullfilment_AS-ISbpmn](https://user-images.githubusercontent.com/73242875/101403979-482d0980-38d6-11eb-8028-7ca61034ceda.png)

_Figure 4: Overview of the billing process._

