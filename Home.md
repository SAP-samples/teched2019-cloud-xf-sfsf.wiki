# Integrating Employee Onboarding Application with SAP SuccessFactors

## Overview

Onboarding administrators can use the Employee Onboarding extension application deployed on SAP Cloud Platform to manage the onboarding of the recently relocated employees. 
To enable the application to **retrieve employee** data from the SAP SuccessFactors so that the onboarding administrators can operate that data, you need to set up the extension application's connectivity to the SAP SuccessFactors system, and configure the application to **consume events** defined in that system. 

After the integration with SAP SuccessFactors, the Employee Onboarding application can access the SAP SuccessFactors profiles of the onboarding administrator and the relocated users. As a result, the onboarding administrators will be able to perform the following tasks in the application's UI:
* View their SAP SuccessFactors profile picture
* View a list of the onboarding requests from SAP SuccessFactors
* Access the profiles of the users that need to be onboarded
* Use the **_Complete_** button to complete the respective TODOs in SAP SuccessFactors

![](pictures/Page5-Step4-Result.png)

### Process Flow

1. Configure the connectivity to SAP SuccessFactors. See [Configure Employee Onboarding Connectivity to SAP SuccessFactors](1.-Configure-Employee-Onboarding-Connectivity-to-SAP-SuccessFactors). 
2. Enable the application to consume SAP SuccessFactors events. See [Enable the Employee Onboarding Application to Consume SAP SuccessFactors Events](2.-Enable-the-Employee-Onboarding-Application-to-Consume-SAP-SuccessFactors-Events).


