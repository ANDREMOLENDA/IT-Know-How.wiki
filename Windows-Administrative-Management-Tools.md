# Windows Administrative Management Tools mit ihren Abkürzungen

#Auflistung installierter Managment Tools per PowerShell
Get-ChildItem -Path C:\Windows\system32\* -Include *.msc | Sort-Object -Property Extension | Select-Object -Property Name | Format-Wide -Column 1_

* azman.msc                                                                                                                                                                                                   
* virtmgmt.msc                                                                                                                                                                                                
* tpm.msc                                                                                                                                                                                                     
* taskschd.msc                     | Aufgabenplanung (TaskSheduler)                                                                                                                                                                           
* services.msc                                                                                                                                                                                                
* secpol.msc                                                                                                                                                                                                  
* rsop.msc                                                                                                                                                                                                    
* printmanagement.msc                                                                                                                                                                                         
* perfmon.msc                                                                                                                                                                                                 
* lusrmgr.msc                                                                                                                                                                                                 
* gpedit.msc                                                                                                                                                                                                  
* fsmgmt.msc                                                                                                                                                                                                  
* eventvwr.msc                                                                                                                                                                                                
* diskmgmt.msc                                                                                                                                                                                                
* DevModeRunAsUserConfig.msc                                                                                                                                                                                  
* devmgmt.msc                                                                                                                                                                                                 
* compmgmt.msc                                                                                                                                                                                                
* comexp.msc                                                                                                                                                                                                  
* certmgr.msc                       | Zertifikats Manager Benutzer                                                                                                                                                                                      
* certlm.msc                        | Zertifikats Manager Computer                                                                                                                                                                                                                                                                                                                                                                
* WF.msc                            | Windows Defender Firewall 
* WmiMgmt.msc                       | Windows Defender Firewall 





