## Installation of the ServiceBroker
In order to install the ServiceBroker and all other artifacts, you need to run the Install.ps1 file in the Release package, which will do the following:
- copy the ServiceBroker binaries (**K2Field.AdoNetHelper.ServiceBroker.dll**) to the ..\K2 Blackpearl\ServiceBroker\ folder;
- register the Service Type with the name **'K2Field_AdoNetHelper_ServiceBroker'**;
- deploys the Test package, which contains the following artifacts:
   - ServiceInstance;
   - SmartObjects, some of which already contain data for testing;
   - Examples of Views and Forms, which demonstrate various application of the Broker;

## Service Authentication
Since the main idea of the Service Broker is to run the ADO.NET queries dynamically, the following Authentication Modes may be used with the Service Type:
- Impersonate;
- ServiceAccount;
But you need to take into account, that all the SmartObjects, which will be subsequently called from ADO.NET queries, will use the authentication of their Service Instances.

## Configuration of the Service Instance
After you ran the installer, you will have a pre-configured Service Instance, installed on your K2 Server. But you can configure the Service Instance manually. Below you can see the description of the Service Instance Configuration parameters:
- **SMO System Name** - this is the system name of the SmartObject, which will contain your dynamic placeholders and the associated ADO.NET queries. In the test package this System SMO is called _K2Field_EmailTemplate_SMO_Placeholders_. For a detailed explanation of the Schema for such SMO, please, see the section below;
