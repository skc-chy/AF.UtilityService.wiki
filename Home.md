## Introduction

The AF.UtilityServices is an Utility component for Dot net projects. In day to day development, we need some common utility functions, like Encryption/Decryption, Object mapping etc.

This component provide below utilities.

1) Encryption/Decryption of string with/without salt key. (useful for password encryption)

2) Object mapper

3) Xml Serialize/Deserialize object
How to get

AF.UtilityServices is nuget package. Install it from nuget package manager.

## Implementation guide for AF.UtilityServices

Open Visual studio and create a console application. 

Install AF.UtilityServices package from Nuget.


`Install-Package AF.UtilityServices`


Open **Program.cs** class and write below code to test functionalities.

### Encryption/Decryption without salt key

`var encryptVal = AFUtility.UtilityService.Encrypt("Architecture Foundation");`                                  
`var decryptVal = AFUtility.UtilityService.Dycrypt(encryptVal);`                                       


### Encrypt/Decrypt string with salt key

`var encryptValWithSalt = AFUtility.UtilityService.Encrypt("Architecture Foundation","F123wjt&");`                 
`var decryptValWithSalt = AFUtility.UtilityService.Dycrypt(encryptValWithSalt, "F123wjt&");`                          


### Object Mapping

`var mainObject = new EmployeeEntity() {EmployeeID=Guid.NewGuid(), Name="Architecture Foundation", Address="India", Phone="9999999999", Salary=10.10 };`                                                             

`var targetObject = new MirrorEmployeeEntity();`
`AFUtility.UtilityService.MapObjects(mainObject, targetObject);`                                      


### XML Serialization/Deserialization object

`var obj = new EmployeeEntity() { EmployeeID = Guid.NewGuid(), Name = "Architecture Foundation", Address = "India", Phone = "9999999999", Salary = 10.10 };`                                                               

`var xmlserializedObj = AFUtility.UtilityService.Serialized(obj);`                                          
`var DeserializedObj = AFUtility.UtilityService.Deserialized<EmployeeEntity>(xmlserializedObj);`                     

**If you have any comments or suggestions, Please write to : skc.chy@gmail.com with subject line : AF.UtilityServices**
