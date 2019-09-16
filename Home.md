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

### Prerequisites
In order to use the Employee Onboarding application you'll need to have the following environment configured:

* SAP Cloud Platform with Cloud Foundry environment
   * At least 1GiB _**Application Runtime**_ service quota for the _**MEMORY**_ plan.
   * 1 unit of the _**Destination**_ service quota for the _**lite**_ plan.
   * _**Enterprise Messaging**_ service instance with the _**default**_ plan named `messaging`.
   * **_Authorization & Trust Management_** service instance with the _**application**_ plan named `xsuaa-authentication`.
   * Role collection containing _**ManageRole**_ and _**ReadRole**_ roles for the _**Enterprise Messaging Hub**_, mapped to the user you'll be using to configure the application.
   * Role collection containing _**Onboarder**_ role for the _**Employee Onboarding**_ application, mapped to the user you'll be using to access the application.
   * _**SAP Cloud Platform Identity Authentication**_ tenant with configured trust with the _**SAP Cloud Platform**_ subaccount.
* SAP SuccessFactors company
   * Configured trust with the same _**SAP Cloud Platform Identity Authentication**_ tenant with your SAP SuccessFactors users replicated in it. 


### Process Flow

1. Configure the connectivity to SAP SuccessFactors. See [Configure Employee Onboarding Connectivity to SAP SuccessFactors](1.-Configure-Employee-Onboarding-Connectivity-to-SAP-SuccessFactors). 
2. Enable the application to consume SAP SuccessFactors events. See [Enable the Employee Onboarding Application to Consume SAP SuccessFactors Events](2.-Enable-the-Employee-Onboarding-Application-to-Consume-SAP-SuccessFactors-Events).


