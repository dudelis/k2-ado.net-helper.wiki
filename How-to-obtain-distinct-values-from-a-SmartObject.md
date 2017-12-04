Let's imagine, you need to populate a Listing control (DropDown or anything else) with distinct values from a certain SMO. You can easily achieve this with the help of the current ServiceBroker.
For the demo purposes I will be using a SmartObject with the following values, where _Name_ property will be used as a DisplayName and _Value_ - as a value for a Listing control:
![](https://github.com/dudelis/k2-ado.net-helper/blob/master/Images/Smo_TestValues.png) 

1. Configure a new ServiceObject for your ServiceInstance by adding the following json. For the current tutorial we can assume, that a Value will be of Number type and the DisplayName will be Text.
```
[  
   {  
      "SoName":"ListingControlValues",
      "Properties":[  
         {  
            "Name":"Value",
            "Type":"Number"
         },
         {  
            "Name":"DisplayName",
            "Type":"Text"
         }
      ]
   }
]
```
After doing this, you will see the following structure of your Service Instance:

![](https://github.com/dudelis/k2-ado.net-helper/blob/master/Images/ServiceInstanceStructure.png)

2. Create a SmartObject from the generated ServiceInstance
3. Add a DropDown control onto your view and map it to the newly created SmartObject:
![](https://github.com/dudelis/k2-ado.net-helper/blob/master/Images/Wiki_DropDownConfiguration.png)
4. Add the following query into _AdoQuery_ field, which is used as an input parameter to populate the Listing control:

`SELECT DISTINCT [Value] AS [Value], [Name] AS [DisplayName] FROM Test_Smo_ValuesForDropDown`
![](https://github.com/dudelis/k2-ado.net-helper/blob/master/Images/Wiki_PopulateRuleConfiguration.png)
5. Open your view and check the values in the dropdown control:
![](https://github.com/dudelis/k2-ado.net-helper/blob/master/Images/Wiki_PopulatedDropDown.png)
