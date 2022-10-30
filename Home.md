https://[azuredevops.qatarairways.com.qa](https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_apps/hub/ms-devlabs.team-retrospectives.home)/devops/Digital%20Commercial/Galaxy_GlobalSales/_apps/hub/ms-devlabs.team-retrospectives.home

https://[azuredevops.qatarairways.com.qa](https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_apps/hub/ms-devlabs.team-retrospectives.home)/devops/Digital%20Commercial/Galaxy_GlobalSales/_apps/hub/ms-devlabs.team-retrospectives.home

[bagdogra@mailinator.com](mailto:bagdogra@mailinator.com)[Q](mailto:Qatar@123)

0ec03489-224e-4c71-bece-06b4f65714b9

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/QLAS/_git/QLAS_API/pullrequest/40097?_a=overview

Q[atar@123](mailto:Qatar@123)


http://dohqdglx08:9000/about
[1:21 PM] Chandravathi Thumati
[abdullaaug2902@mailinator.com](mailto:abdullaaug2902@mailinator.com)

[1:21 PM] Chandravathi Thumati
[Qatar@123](mailto:Qatar@123)
galaxy
rT&[{agd@57
https://[sonar.qatarairways.com.qa](https://sonar.qatarairways.com.qa/dashboard?id=Galaxy_SME)/dashboard?id=Galaxy_SME
https://sonar.qatarairways.com.qa/projects/favorite

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_git/CorporatePortal/pullrequest/39305?path=%2FQR.GALAXY.SME%2FQR.GALAXY.SME.BC%2FLeadBC.cs&_a=overview




https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_git/AngularWeb/pullrequest/39208?_a=overview

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_git/CorporatePortal/pullrequest/39305?path=%2FQR.GALAXY.SME%2FQR.GALAXY.SME.BC%2FLeadBC.cs&_a=overview

gamunupa2@gmail.com
[2:23 PM] Juvy Geroche Aujero
ceowife@testjuvysync.com

696ad79d-efb1-4af2-9b1f-04a2174f0492


QR.GALAXY.ServicesRef.ExternalServiceInterfaceSvc.dll
Test Juvy Manage FFP Process
VERIFICATIONURL
EnroleNCPCorporate
[1:40 PM] Juvy Geroche Aujero
[bebu@bel.qatarairways.sf](mailto:bebu@bel.qatarairways.sf)
2022-08-31 09:03:24.6599 [98] Severity:INFO Deal Code:INC6U

2022-08-31 09:03:24.6599 [98] Severity:INFO Inside Persistence

2022-08-31 09:03:24.6599 [98] Severity:INFO Inside Persistence

2022-08-31 09:03:25.1070 [98] Severity:DEBUG ExternalServiceCallBack FAILED :INC6U Request Object:QR.GALAXY.AccountManagement.DTO.QlasSyncObject

2022-08-31 09:03:25.1070 [98] Severity:WARN ExternalServiceCallBack method error: Object reference not set to an instance of an object.

2022-08-31 09:03:25.1160 [98] Severity:WARN Object reference not set to an instance of an object.

2022-08-31 09:03:25.1160 [98] Severity:INFO Deal Code:AUCFK

2022-08-31 09:03:25.1160 [98] Severity:INFO Inside Persistence

2022-08-31 09:03:25.1430 [98] Severity:INFO Inside Persistence

2022-08-31 09:03:25.5181 [98] Severity:DEBUG ExternalServiceCallBack FAILED :AUCFK Request Object:QR.GALAXY.AccountManagement.DTO.QlasSyncObject

2022-08-31 09:03:25.5211 [98] Severity:WARN ExternalServiceCallBack method error: Object reference not set to an instance of an object.

2022-08-31 09:03:25.5211 [98] Severity:WARN Object reference not set to an instance of an object.


GBC0A 

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_git/AngularWeb/pullrequest/38047?_a=files

[TESTJUVYSYNC 
Zaq0003  
[12:16 PM] Sri Prasanna Venkatesh Venugopal

 [12:16 PM] Sri Prasanna Venkatesh Venugopal

 jeovy.gerochi@testjuvysync.galaxy

[jeovy.gerochi@testjuvysync.galaxy](mailto:jeovy.gerochi@testjuvysync.galaxy)

[jeovy.gerochi@testjuvysync.galaxy](mailto:jeovy.gerochi@testjuvysync.galaxy)
[reg2test@mailinator.com](mailto:reg2test@mailinator.com)

[newcpsudhamurthy@mailinator.com](mailto:newcpsudhamurthy@mailinator.com) /Qatar@123

[4:43 PM] Nakul Ramesh Kalkotwar
[sailajahome@mailinator.com](mailto:sailajahome@mailinator.com)[/Qatar@123](mailto:/Qatar@123)
trackcode HQB1K, [soldier2@mailinator.com](mailto:soldier2@mailinator.com)
UpdateAccountServiceRequest  

// QR.GALAXY.LeadManagement.Services.LeadSvc
public string FFPProcessing(List<FfpInterfaceLog> ffpInterfaceLogs)
{
    string text = string.Empty;
    string text2 = string.Empty;
    QRLogger.LogInformation("START FFPProcessing()");
    try
    {
        if (ffpInterfaceLogs != null && ffpInterfaceLogs.Count<FfpInterfaceLog>() > 0)
        {
            APIProxyHelper aPIProxyHelper = new APIProxyHelper();
            List<FfpInterfaceLog> ffpLogs = new List<FfpInterfaceLog>();
            List<FfpInterfaceLog> ncpffpLogs = new List<FfpInterfaceLog>();
            ffpInterfaceLogs.ToList<FfpInterfaceLog>().ForEach(delegate(FfpInterfaceLog ffp_Log)
            {
                if (ffp_Log.ProductCode != "NCP")
                {
                    FfpInterfaceLog ffpInterfaceLog = new FfpInterfaceLog();
                    if (ffp_Log.TryCopy(ffpInterfaceLog))
                    {
                        ffpLogs.Add(ffpInterfaceLog);
                        return;
                    }
                }
                else
                {
                    FfpInterfaceLog ffpInterfaceLog2 = new FfpInterfaceLog();
                    if (ffp_Log.TryCopy(ffpInterfaceLog2))
                    {
                        ncpffpLogs.Add(ffpInterfaceLog2);
                    }
                }
            }
            );
            try
            {
                if (ffpLogs != null && ffpLogs.Any<FfpInterfaceLog>())
                {
                    text2 = aPIProxyHelper.Get<SMEClient>().SME_FFPProcessing(ffpLogs);
                }
                else
                {
                    if (ncpffpLogs != null && ncpffpLogs.Any<FfpInterfaceLog>())
                    {
                        QRLogger.LogInformation("NCP FFPProcessing()" + ncpffpLogs.Count<FfpInterfaceLog>());
                        text2 = aPIProxyHelper.Get<AccountManagementClient>().NCP_FFPProcessing(ncpffpLogs);
                        QRLogger.LogInformation("NCP END FFPProcessing()");
                    }
                }
                if (!string.IsNullOrEmpty(text2))
                {
                    text += text2;
                }
                QRLogger.LogInformation("END FFPProcessing()");
            }
            catch (Exception ex)
            {
                string text3 = "SME API Error :" + ex.ToString();
                text += text3;
                QRLogger.LogInformation(text3);
                return text;
            }
        }
    }
    catch (Exception ex2)
    {
        QRLogger.LogInformation("ERROR FFPProcessing()");
        QRLogger.LogInformation(ex2.Message);
    }
    return text;
}




 smetestaug21@mailinator.com /Qatar@123
sf responseMessage   [{"message":"Not allowed to update Birthdate as its a PII data","errorCode":"FIELD_CUSTOM_VALIDATION_EXCEPTION","fields":[]}] 
gamunu11072022@gmail.com
HQB19
<glxSecondaryButton 

srh_corp_employees_pr

QAQ00EJ 
vsudhakar@virtusa.com
khushbu.charan@itcinfotech.com

Hi Khushbu

Please take below SP from UAT and include in next promote.

pkg_incentive_20.get_contact_details_pr


Created  a BB Account 
Converted  in to a NCP account.
Terminated BB Incentive and not required to Sync with QLAS since BB account has Qrewards in QLAS.
Tried to add CP to NCP Account.
Add CP for NCP not working due to NCP didn't sync to QLAS since no QRewards Added in Galaxy. 




hhskJwSrlPoomeygakoK3w==
reception@petroserv-limited.com


f6f9f179-a0b8-40c2-8443-37b4ce20fe78

http://localhost:2763/qapi/IncentiveManagement/GenerateAgreemtnReportGET?srcRefId=44579&srcRefType=INCENTIVE
key - MAGIQSTC
Value: xkiKUNcVlcA=

NCPQASTC

('USQ0174','USQ0175')
QAQ00EJ - CP change not syncing
https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/205698


EGC93 - CP change not syncing
https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/205700


select * from service_log_hdr sl where sl.source_reference = 51333 order by 1 desc

cb4d3834-9125-49ef-bf86-7d2e769ab3af

2c389b24-b509-4b93-87d7-71f9eef22106  Travel@precisionhcc.com  USQ0174

Select  h.* ,lh.status from inc_hdr h,lead_header lh  where h.source_reference=lh.lead_header_id   and h.sales_product_code='NCP'
and lh.golden_opportunity_id is null and lh.status='QUALIFIED'

 order by 1 desc

I submitted  until tariff for the Account  SMITH TECHNOLOGIES and contact CP - [cpsmithbb@gmail.com](mailto:cpsmithbb@gmail.com)


Effective_from__c and Effective_to__c


srh_corp_employees_pr


Effective_from__c and Effective_to__c
EFFECTIVE_FROM__C and EFFECTIVE_TO__C

SELECT * FROM Ls_Member_Travel_Crdnator LC WHERE LC.Email_Id = 'localcp22@gmail.com' 
07086816-8e5c-4b38-81c0-b5c023a83ecf


1f940e47-d4d6-43d3-82d8-81f435eec1e5  on Add

Select  inc.sales_product_code, LH.Sales_Product_Code, LH.LEAD_HEADER_ID from offer_deal_codes odc ,inc_hdr inc ,lead_header lh where odc.inc_hdr_id=inc.inc_hdr_id and inc.source_reference=lh.lead_header_id
 
and odc.profile_ref_key='324908a5-28bb-4989-9493-4bc640f00473';



SELECT ih.*, ih.sales_product_code, LH.Sales_Product_Code, LH.LEAD_HEADER_ID,LH.LEAD_SUBJECT ,LH.Created_Date FROM 
Offer_Deal_Codes  ODC  inner JOIN Account_Subscriptions ACCS ON ODC.ACCOUNT_SUBSCRIPTION_ID = ACCS.ACCOUNT_SUBSCRIPTION_ID
INNER JOIN Lead_Header  LH ON ACCS.CUSTOMER_PROFILE_ID  = LH.CUSTOMER_PROFILE_ID
inner join Inc_Hdr  ih  ON ODC.INC_HDR_ID = ih.inc_hdr_id
WHERE ODC.PROFILE_REF_KEY ='324908a5-28bb-4989-9493-4bc640f00473';  

productCode: "BEYONDBUS"
validationCode: "324908a5-28bb-4989-9493-4bc640f00473"

fkollikkavil@qatarairways.com.qa

panow@gmail.com

shenry@afreximbank.com

trisha@gmail.com

Account Name: Test810033

[810033qr.suman56@gmail.com](mailto:810033qr.suman56@gmail.com)*



*********************************

Account Name: Test406511

406511qr.suman56@gmail.com

https://[aemuat.qatarairways.com.qa](https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/reset-password.html?activityCode=SME&token=86Y86414995AES171F58H14X9T24299DW42&platform=QLAS)/content/global/en/corporate-travel/reset-password.html?activityCode=SME&token=86Y86414995AES171F58H14X9T24299DW42&platform=QLAS

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/201733
201733 Able to login to portal after deleting CP from SF - GLOBAL
acheivebb.global@gmail.com

https://[aemuat.qatarairways.com.qa](https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=4ac1eafd-cd18-44f5-8edb-a4e1b9387046)/content/global/en/corporate-travel/join-now-verification.html?vid=4ac1eafd-cd18-44f5-8edb-a4e1b9387046

[globalpasf@gmail.com](mailto:globalpasf@gmail.com)

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/150391

Add/Create A Program Admin - Global Corporate

https://[aemuat.qatarairways.com.qa](https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/reset-password.html?activityCode=SME&token=XE454389427MPU988195RVC9113G950I975&platform=QLAS)/content/global/en/corporate-travel/reset-password.html?activityCode=SME&token=XE454389427MPU988195RVC9113G950I975&platform=QLAS


?vid=414497cb-3a76-4df5-9ad2-54a6f1e8eec6
vid=1cdbde9a-4662-4aa4-b7ad-250d42deec33
vid=dd1a3f85-a921-42b6-96d4-7149aa341969

select * from contacts_stage order by 1 desc
select * from accounts_stage order by 1 desc;
select * from ibm_mq_log where created_date > '30-JUN-22' order by 3 desc;


globalqtest@gmail.com
  
[acheivebb.global@gmail.com/Qatar@123](mailto:acheivebb.global@gmail.com/Qatar@123)
Customer_Active__C to Portal_Access__c

sf responseMessage   [{"message":"No such column 'Customer_Active__c' on sobject of type Contact","errorCode":"INVALID_FIELD"}] 

daya123@gmail.com

Contact_Passport_Dtl
EffectiveTo
Qatar@123
 
[beyondbusiness@qatarairways.com.qa](mailto:beyondbusiness@qatarairways.com.qa).


shenry@afreximbank.com 

SELECT * FROM Mst_Code_Dtl   CDD WHERE CDD.CODE_TYPE  ='INDSTRYTYP' AND   ACTIVE ='Y' 

https://[aemuat.qatarairways.com.qa](https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/reset-password.html?activityCode=SME&token=H6312IL85411X80KW58P447N5U8Q6941463&platform=QLAS)/content/global/en/corporate-travel/reset-password.html?activityCode=SME&token=H6312IL85411X80KW58P447N5U8Q6941463&platform=QLAShttps://[aemuat.qatarairways.com.qa](https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/reset-password.html?activityCode=SME&token=H6312IL85411X80KW58P447N5U8Q6941463&platform=QLAS)/content/global/en/corporate-travel/reset-password.html?activityCode=SME&token=H6312IL85411X80KW58P447N5U8Q6941463&platform=QLAS

194323 AEM Portal_Contract validity is not displayed in portal

surya.progad@gmail.com

 c35c2222-4c4b-4bd9-987b-7c8a065518be

<habiba.salum@hyatt.com>
dd4ab1c8-239d-4e58-b62c-9e58b1dc70d1

FFPNumber 720174083


;ganbukkarasu@qatarairways.com.qa;monisharavi@virtusa.com


43cc8d5f-2b15-41a6-964e-6f5d5d3dc8ec

radubey@cog.qatarairways.com.qa

satyabrata.nag@salesforce.com
ErrorCode<ERRCA0017>:SubStatus<ES0006>:T
ere is a temporary failure. Please retry later. (One or more specified Cache servers are unavailable, 
which could be caused by busy network or servers. Ensure that security permission has been granted 
for this client account on the cluster and that the AppFabric Caching Service is allowed through
 the firewall on all cache hosts. Retry later.)


{
      "AccountId" = "0018L000007R41sQAC",
                "FirstName" = "Gamunu",
                    "LastName" = "",
                    "Salutation" = "",
                    "Birthdate" = "",           
                    "Department" = "Dev",
                    "Email" = "",
                    "Calling_Code_Mobile__c = "IN(+91)-",
                    "Calling_Code_Phone__c  = "IN(+91)-",
                    "MobilePhone = "0789665",
                    "Phone" = "09876333",
                    "Portal_Role__c" = "PAADMIN"
}

services/data/v53.0/sobjects/{recordType}


SaveAdminDetails 

{
  "validationCode": "8e44abe-06c3-42f7-934b-b262f5fcaee0",
  "contactDetails": [
    {
      "action": "I",
      "title": "MR",
      "dob": "2022-05-25T06:29:18.497Z",
      "callingBusinessCountryCode": "IN",
      "businessPhone": "IN(+91)-1233463466",
      "passportNO": "567854",
      "passportExpiryDate": "2022-05-25T06:29:18.497Z",
      "passportIssuedCountry": "IN",
      "ffpNo": "string",
      "firstName": "Gamunu",
      "lastName": "Amunugama",
      "emailAddress": "gamunuSFTest@gmail.com",
      "isSMEAdmin": false,
      "isProgramAdmin": true,
      "mobileNumber": "IN(+91)-4553463466",
      "callingMobileCountryCode": "IN",
      "jobTitle": "Test",
      "department": "Test",
      "validationCode": "",
      "sfGoldenId": "string",
      "sfAccountGoldenId": "string",
      "contactCommunications": [
      ]
    }
  ]
}


testchonjune1902@outlook.com

GetQLASTierCode(string galaxyTier)
        public const string GALAXY_TIER_ACCELARATE = "ACCELARATE";
        public const string GALAXY_TIER_ASCENT = "ASCENT";
        public const string GALAXY_TIER_ELEVATE = "ELEVATE";
        public const string GALAXY_TIER_GOLD = "GOLD";
        public const string GALAXY_TIER_PLATINUM = "PLAT";
        public const string GALAXY_TIER_PLATINUMPLUS = "PLATPLUS";


[12:00 PM] K. Jahabar Ali

Products


[12:00 PM] K. Jahabar Ali

http://dohqdglx08/Products/nuget


[12:01 PM] K. Jahabar Ali

Framework


[12:01 PM] K. Jahabar Ali

http://dohqdglx08/Framework/nuget/



https://[azuredevops.qatarairways.com.qa]
Galaxy_fwk
https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/_packaging/Galaxy_fwk/nuget/v3/index.json)/devops/Digital%20Commercial/_packaging/Galaxy_fwk/nuget/v3/index.json


193642 BUG 193643 

FetchCompanyDetailsandTA 

FetchEmployeeDetails

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_git/SalesIncentivePrograms/pullrequest/34296?_a=overview


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_git/CorporatePortal/pullrequest/34236

gamunu08062022

179188 Prod Bugs

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/179188


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_git/CorporatePortal/pullrequest/34236?_a=overview

anandku@virtusa.com
spvenugopal@qatarairways.com.qa

sisaha@cog.qatarairways.com.qa

SELECT * FROM notification_hdr H WHERE H.SOURCE_CTGRY ='CPEMAILID' ORDER BY 1 desc;
SELECT * FROM notification_hdr H WHERE H.SOURCE_REF  LIKE '%7702|64797%' ORDER BY 1 desc;

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_git/SalesIncentivePrograms/pullrequest/34076

CPEMAILID   no excuting

7702|64797

Gamunu@johnkeellsit.com

[gamunugama@qatarairways.com.qa](mailto:gamunugama@qatarairways.com.qa)

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_git/SalesIncentivePrograms/pullrequest/33985

sandra.papadopoulos@tdk.com

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_git/CorporatePortal/pullrequest/33895

https://aemuat.qatarairways.com.qa/en/corporate-travel/join-now.html

https://qrb2bpassenger--uat.my.salesforce.com/

[4:48 PM] Juvy Geroche Aujero
imranshaukat2000@gmail.com

[4:49 PM] Juvy Geroche Aujero
imran@fortix.co.uk



https://[aemuat.qatarairways.com.qa](https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=NCP%26c88174b7-b6eb-45d8-97f3-2a8805399180)/content/global/en/corporate-travel/join-now-verification.html?vid=NCP%26c88174b7-b6eb-45d8-97f3-2a8805399180

pi_product_code BEYONDBUS  
pi_customer_type CORP
pi_created_from 02/02/2019
pi_created_to 02/02/2022
pi_application_code GALAXY
pi_user_name 25852  

pi_soto_ind  N
pi_page_number 1
pi_page_size
pkg_incentive_20.Incentive_BB_search_pr


<ContactDetailsResponse xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/QR.GALAXY.SME.DTO"><Action xmlns="http://schemas.datacontract.org/2004/07/Qraft.Common">U</Action><ValidationErrors i:nil="true" xmlns="http://schemas.datacontract.org/2004/07/Qraft.Common" /><ContactDetails><ContactDetailCustom><Action xmlns="http://schemas.datacontract.org/2004/07/Qraft.Common">U</Action><ValidationErrors i:nil="true" xmlns="http://schemas.datacontract.org/2004/07/Qraft.Common" /><BusinessPhone>9725841612</BusinessPhone><CallingBusinessCountryCode>US</CallingBusinessCountryCode><CallingCodeBusinessPhone>+1</CallingCodeBusinessPhone><CallingCodeMobileNumber i:nil="true" /><CallingMobileCountryCode i:nil="true" /><DOB>1958-03-14T00:00:00</DOB><Department>Sales</Department><EmailID>jesusesparza@tx.rr.com</EmailID><FFPNumber /><FirstName>Jesus </FirstName><IsProgramAdmin>N</IsProgramAdmin><IsSMEAdmin>Y</IsSMEAdmin><JobTitle>Corporate Sales Manager</JobTitle><LastName>Esparza</LastName><MobileNumber /><Nationality /><PageNumber>0</PageNumber><PageSize>0</PageSize><PassportExpiryDate>2022-06-03T00:00:00</PassportExpiryDate><PassportIssuedCountry>US</PassportIssuedCountry><PassportNumber>494289635</PassportNumber><Remarks i:nil="true" /><Title>MR</Title><VerificationCode>6d6f8bfc-3e7f-44ba-96e3-28883e6ecb94</VerificationCode></ContactDetailCustom><ContactDetailCustom><Action xmlns="http://schemas.datacontract.org/2004/07/Qraft.Common">U</Action><ValidationErrors i:nil="true" xmlns="http://schemas.datacontract.org/2004/07/Qraft.Common" /><BusinessPhone>9725841212</BusinessPhone><CallingBusinessCountryCode>AI</CallingBusinessCountryCode><CallingCodeBusinessPhone>+1</CallingCodeBusinessPhone><CallingCodeMobileNumber>+1</CallingCodeMobileNumber><CallingMobileCountryCode>AI</CallingMobileCountryCode><DOB>1969-10-01T00:00:00</DOB><Department /><EmailID>jdoeeeeeeeeeeeeeee@gmail.com</EmailID><FFPNumber /><FirstName>Jane</FirstName><IsProgramAdmin>Y</IsProgramAdmin><IsSMEAdmin>N</IsSMEAdmin><JobTitle>PA Admin</JobTitle><LastName>Doe</LastName><MobileNumber>8174362345</MobileNumber><Nationality /><PageNumber>0</PageNumber><PageSize>0</PageSize><PassportExpiryDate>2024-10-01T00:00:00</PassportExpiryDate><PassportIssuedCountry>US</PassportIssuedCountry><PassportNumber>456232945</PassportNumber><Remarks i:nil="true" /><Title>MS</Title><VerificationCode>b48c70c1-40f4-427e-84cc-d5139ceaaf55</VerificationCode></ContactDetailCustom><ContactDetailCustom><Action xmlns="http://schemas.datacontract.org/2004/07/Qraft.Common">U</Action><ValidationErrors i:nil="true" xmlns="http://schemas.datacontract.org/2004/07/Qraft.Common" /><BusinessPhone /><CallingBusinessCountryCode i:nil="true" /><CallingCodeBusinessPhone i:nil="true" /><CallingCodeMobileNumber i:nil="true" /><CallingMobileCountryCode i:nil="true" /><DOB>2000-12-01T00:00:00</DOB><Department>IT</Department><EmailID>bsmith@gmail.com</EmailID><FFPNumber /><FirstName>Bill</FirstName><IsProgramAdmin>N</IsProgramAdmin><IsSMEAdmin>N</IsSMEAdmin><JobTitle>IT</JobTitle><LastName>Smith</LastName><MobileNumber /><Nationality /><PageNumber>0</PageNumber><PageSize>0</PageSize><PassportExpiryDate>2024-10-02T00:00:00</PassportExpiryDate><PassportIssuedCountry>US</PassportIssuedCountry><PassportNumber>232354675</PassportNumber><Remarks i:nil="true" /><Title>MR</Title><VerificationCode>9875e07a-a57c-4300-97c7-c62cece4af24</VerificationCode></ContactDetailCustom><ContactDetailCustom><Action xmlns="http://schemas.datacontract.org/2004/07/Qraft.Common">U</Action><ValidationErrors i:nil="true" xmlns="http://schemas.datacontract.org/2004/07/Qraft.Common" /><BusinessPhone /><CallingBusinessCountryCode i:nil="true" /><CallingCodeBusinessPhone i:nil="true" /><CallingCodeMobileNumber i:nil="true" /><CallingMobileCountryCode i:nil="true" /><DOB>2000-12-01T00:00:00</DOB><Department>IT</Department><EmailID>wchung@yahoo.com</EmailID><FFPNumber /><FirstName>Walter</FirstName><IsProgramAdmin>N</IsProgramAdmin><IsSMEAdmin>N</IsSMEAdmin><JobTitle>IT</JobTitle><LastName>Chung</LastName><MobileNumber /><Nationality /><PageNumber>0</PageNumber><PageSize>0</PageSize><PassportExpiryDate>2028-04-06T00:00:00</PassportExpiryDate><PassportIssuedCountry>US</PassportIssuedCountry><PassportNumber>2342321234</PassportNumber><Remarks i:nil="true" /><Title>MR</Title><VerificationCode>b0f9657f-9de4-439a-91d6-89a18eff0643</VerificationCode></ContactDetailCustom></ContactDetails><Errors i:nil="true" /><PageNumber>1</PageNumber><PageSize>999999999</PageSize><ProductCode>BEYONDBUS</ProductCode><ValidationCode>b608c6eb-c448-43ea-bf55-1af3e232de95</ValidationCode></ContactDetailsResponse> 



[jesusesparza@tx.rr.com](mailto:jesusesparza@tx.rr.com)
Incentive_BB_search_pr


 PAADMIN

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/loginpage.html?activityCode=SME


https://qrb2bpassenger--uat.my.salesforce.com/

https://aemuat.qatarairways.com.qa/en/corporate-travel/join-now.html

1c87342f-3b29-48cb-9fd4-e2381f108fec

qr.suman26@gmail.com


[2:08 PM] Gopinath Varadharaj Anbukkarasu
[ganbukkarasu@qatarairways.com.qa](mailto:ganbukkarasu@qatarairways.com.qa)

[2:08 PM] Gopinath Varadharaj Anbukkarasu
[Iamgopi@5](mailto:Iamgopi@5)


[ { "message" : "Portal Role: bad value for restricted picklist field: PROGRAMADMIN", "errorCode" : "INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST", "fields" : [ "Portal_Role__c" ] } ]

PROGRAMADMIN


[ {
  "message" : "Portal Role: bad value for restricted picklist field: PROGRAMADMIN",
  "errorCode" : "INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST",
  "fields" : [ "Portal_Role__c" ]
} ]

0038L0000040US8QAM
[ {
  "message" : "Portal Role: bad value for restricted picklist field: PA",
  "errorCode" : "INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST",
  "fields" : [ "Portal_Role__c" ]
} ]

[ {
  "message" : "Portal Role: bad value for restricted picklist field: PROGRAMADMIN",
  "errorCode" : "INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST",
  "fields" : [ "Portal_Role__c" ]
} ]


PROGRAMADMIN


0038L0000040TIyQAM

[{"message":"Unable to create/update fields: IsDeleted. Please check the security settings of this field and verify that it is read/write for your profile or permission set.","errorCode":"INVALID_FIELD_FOR_INSERT_UPDATE","fields":["IsDeleted"]}]


0038L000003zy1tQAA

ACTIVE/INACTIVE
QR_Status__c 

<SaveEmployeeRequest
	xmlns:i="http://www.w3.org/2001/XMLSchema-instance"
	xmlns="http://schemas.datacontract.org/2004/07/QR.GALAXY.SME.DTO">
	<ContactDetails>
		<InputContactDetail>
			<Action>I</Action>
			<BusinessPhone>+1-6565856766</BusinessPhone>
			<CallingBusinessCountryCode i:nil="true" />
			<CallingMobileCountryCode i:nil="true" />
			<ContactCommunications i:nil="true" />
			<DOB>2000-12-01T00:00:00</DOB>
			<Department>IT</Department>
			<EmailAddress />
			<FFPNo />
			<FirstName>mdsa</FirstName>
			<IsProgramAdmin>false</IsProgramAdmin>
			<IsSMEAdmin>false</IsSMEAdmin>
			<JobTitle>IT</JobTitle>
			<LastName>dddj</LastName>
			<MobileNumber>+1-6565856766</MobileNumber>
			<PassportExpiryDate>2022-05-25T00:00:00</PassportExpiryDate>
			<PassportIssuedCountry>AL</PassportIssuedCountry>
			<PassportNO>kjkb34</PassportNO>
			<Title>CAPT</Title>
			<ValidationCode i:nil="true" />
		</InputContactDetail>
	</ContactDetails>
	<ProductCode i:nil="true" />
	<ValidationCode>a51f4b0d-6d9a-4da9-8cec-b469a3f5e02c</ValidationCode>
</SaveEmployeeRequest> 


<add key="SubscriptionKey" value="6c253ca4522b46b995b9a3bae3895be0" />

<add key="WebProxyHost" value="proxy.qatarairways.com.qa"/>

    <add key="WebProxyPort" value="8080"/>

    <add key="LOGIN_ENDPOINT" value="https://galaxyapigwuat.qatarairways.com.qa/sfuat_token/token" />

    <add key="API_ENDPOINT" value="https://galaxyapigwuat.qatarairways.com.qa" />

    <add key="username" value="integration_user@qatarairways.com.qa.uat" />

    <add key="password" value="SfGblSal#22aUFQdO7U00a5LMPPcz0Z08J9F" />

    <add key="token" value="token" />

    <add key="clientId" value="3MVG9ooRt4uZ_3Tmelj9rTSeK9HgrlAniRcfKSRDQrMyQuZ4WB.SgQr9ksiH7jP5AONNjn4nszeYdjGqIhy1J" />

    <add key="clientSecret" value="F9C229DA810A00B1D8514F77EDF15A87230F25702BB600039035EA4A74C0B216" />



Update
https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/185726

Create
https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/185747


 https://[azuredevops.qatarairways.com.qa](https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/185726)/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/185726

var taskList = new List<Task>();
                                taskList.Add(Task.Run(() =>
                                {
                                    var result = UpdateContactVerifiationToSF(verifyEmailOutput.contactDetailGoldenId, verifyEmailOutput.contactVerifiedDate).Result;                                   
                                }));
                                Task.WaitAll(taskList.ToArray());      



public async Task<HttpResponseMessage> InsertNewContactToSF()

        {

            try

            {

 

                var client = CreateClient();

                _logger.LogInformation(client.ClientId + client.ClientSecret);

                var login = await client.loginsf();

                _logger.LogInformation("login:" + login);

                _logger.LogInformation(client.AuthToken + client.InstanceUrl);

                string hh = System.DateTime.Now.ToString("yyyy-MM-dd hh:mm:ss");

               

                var cont = new

                {

                    AccountId = "0018L000006nvvSQAQ",

                    Verified_Date__c = Convert.ToDateTime(hh),

                    FirstName = "Anup",

                    LastName="Test",

                    Email="[test@test12234h.com](mailto:test@test12234h.com)",

                    Portal_Role__c= "PROGRAMADMIN"

                };

 

                string webProxyHost = ConfigurationManager.AppSettings["WebProxyHost"];

                string webProxyPort = ConfigurationManager.AppSettings["WebProxyPort"];

                _logger.LogInformation(webProxyHost);

                _logger.LogInformation(webProxyPort);

                HttpClientHandler httpClientHandler = new HttpClientHandler()

                {

                    Proxy = new WebProxy(string.Format("{0}:{1}", webProxyHost, webProxyPort), false)

                    {

                        Credentials = new NetworkCredential(

                        userName: @"T21419",

                        password: "Aridni!190")

                    },

                    PreAuthenticate = false,

                    UseDefaultCredentials = false,

                    Credentials = new NetworkCredential(

                        userName: @"T21419",

                        password: "Aridni!190")

                };

                var response = client.CreateRecord(new HttpClient(httpClientHandler), JsonConvert.SerializeObject(cont), "Contact");

                string responseMessage = response.Content.ReadAsStringAsync().Result;

                if (response.IsSuccessStatusCode)

                {

                    dynamic obj1 = JsonConvert.DeserializeObject<dynamic>(responseMessage);

                    _logger.LogInformation("Record Updated successfully ");

                }

                else

                {

                    dynamic obj1 = JsonConvert.DeserializeObject<dynamic>(responseMessage);

                   

                }

            }

            catch (AggregateException ex)

            {

 

                foreach (var item in ex.InnerExceptions)

                {

                    _logger.LogError(ex.ToString());

                    _logger.LogError(ex.Message.ToString());

                }

                return new HttpResponseMessage(HttpStatusCode.BadRequest);

            }

            return new HttpResponseMessage(HttpStatusCode.OK);

        }

public HttpResponseMessage CreateRecord(HttpClient client, string createMessage, string recordType)

        {

            HttpContent contentCreate = new StringContent(createMessage, Encoding.UTF8, "application/json");

            string uri = $"{InstanceUrl}/services/data/v53.0/sobjects/{recordType}";

            //string uri = $"{InstanceUrl} {API_ENDPOINT}sobjects/{recordType}";

            HttpRequestMessage requestCreate = new HttpRequestMessage(HttpMethod.Post, uri);

            requestCreate.Headers.Add("Authorization", "Bearer " + AuthToken);

            requestCreate.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));

            requestCreate.Content = contentCreate;

 

            HttpResponseMessage response = client.SendAsync(requestCreate).Result;

            return response;

        }
·

\\dohqdglx02\Galaxy_Test\Shared\Gopinath

         AccountGoldenID__c

·         AccountId

·         AssistantGoldenID__c

·         AssistantName

·         AssistantPhone

·         Assistant_Name__c

·         Birthdate

·         Calling_Code_Mobile__c

·         Calling_Code_Phone__c

·         CreatedById

·         CreatedDate

·         Customer_Active__c

·         Customer_Primary_Contact__c

·         Department

·         Description

·         Effective_from__c

·         Effective_to__c

·         Email

·         EmailBouncedDate

·         EmailBouncedReason

·         Fax

·         FirstName

·         GoldenID__c

·         HomePhone

·         Id

·         IndividualId

·         IsDeleted

·         IsEmailBounced

·         Jigsaw

·         JigsawContactId

·         LastActivityDate

·         LastCURequestDate

·         LastCUUpdateDate

·         LastModifiedById

·         LastModifiedDate

·         LastName

·         LastReferencedDate

·         LastViewedDate

·         LeadSource

·         MailingAddress

·         MailingCity

·         MailingCountry

·         MailingCountryCode

·         MailingGeocodeAccuracy

·         MailingLatitude

·         MailingLongitude

·         MailingPostalCode

·         MailingState

·         MailingStateCode

·         MailingStreet

·         Marketing_Opt_in__c

·         MasterRecordId

·         MobilePhone

·         Name

·         OtherAddress

·         OtherCity

·         OtherCountry

·         OtherCountryCode

·         OtherGeocodeAccuracy

·         OtherLatitude

·         OtherLongitude

·         OtherPhone

·         OtherPostalCode

·         OtherState

·         OtherStateCode

·         OtherStreet

·         OwnerId

·         Phone

·         PhotoUrl

·         Portal_Role__c

·         QR_Status__c

·         ReportsToGoldenID__c

·         ReportsToId

·         Salutation

·         SystemModstamp

·         Title

·         Verified_Date__c


[12:27 PM] Romesh Mohan Benjamin
old email - imranshaukat2000@gmail.com

[12:27 PM] Romesh Mohan Benjamin
new email - imran@fortix.co.uk




https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_sprints/backlog/Corporate%20Portal/Galaxy_GlobalSales/Corporate%20Portal/CP%20Sprint%2041?workitem=169593

169593 Sync from Portal to SF when Program Admin is added from Portal for contact creation.







157] INFO  ContactDetailId   332237 
2022-05-18 11:50:05.4271 [157] INFO  FirstName   pavan 

ncptwo36@gmail.com
![image](https://user-images.githubusercontent.com/87808212/169001556-e6d2be50-6b3f-4768-b20b-a3d0c3ce788e.png) 

monisha.qr3@gmail.com 
https://qrb2bpassenger--uat.my.salesforce.com/
https://workbench.developerforce.com/login.php?startUrl=%2Fdescribe.php
 



SME_REG10079  Email is already added for the same IATA

SME_REG10078 Same Email Id cant be duplicated
SME_REG10075 Company Principal or Program Admin cant be a Travel Agent for the given Email
SME_REG10076 Email is associated with a different IATA Number

var duplicatedcpDetails = (from cd in contactDtl
                                 join cc in contactComm on cd.ContactDetailId equals cc.ContactDetailId
                                 join lc in ldContact on cd.ContactDetailId equals lc.ContactDetailId
                                 join ld in leadHdr on lc.LeadHeaderId equals ld.LeadHeaderId
                                                    
                                 where (cc.CommunicationType == LeadConstants.CommunicationType.Email
                                 && cc.CommunicationValue.Trim().ToUpper() == EmailId.Trim().ToUpper()
                                 && (ld.SalesProductCode == LeadConstants.BeyondBusiness || ld.SalesProductCode == LeadConstants.NCP_PROD_CODE)
                                 && ( ld.Status != LeadConstants.Status.REJECTED  ))
                                  
                                 select cd).ToList();


  var fruadDetails = (from cd in contactDtl
                                            join cc in contactComm on cd.ContactDetailId equals cc.ContactDetailId
                                            join ih in incHdr on cd.CustomerProfileId equals ih.CustomerProfileId

                                            where (cc.CommunicationType == LeadConstants.CommunicationType.Email
                                            && cc.CommunicationValue.Trim().ToUpper() == EmailId.Trim().ToUpper()
                                            && ih.Status == INCConstants.STATUS_TERMINATED)

                                            select cd);


                        if (fruadDetails != null && fruadDetails.Any())
                        {
                            errorCode = 3;
                            return errorCode;
                        }







https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=5786b911-9f1e-45ff-bd02-2af754f94029

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=53515cdf-bb27-4300-b4a5-98c3e346607c

uat.qrtest
pkg_incentive_comp_pkg.SME_Retreive_Retro_ticket_pr


 public const string IncType = "BASIC";
 Public const string PayoutType = "MILES";
 public const string IncModel = "BACKEND";
 BEYONDBUS
  LastName = ticketDetailsRequest.LastName;

 remove157
 rt.TicketNumber = Convert.ToInt64(tktNo);


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/180513

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/125061

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=6a42ee5d-6911-44ac-870d-0a2c22747f42


ncpcp0503@gmail.com

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=4968348c-cd9f-4763-a519-54ec322afbdb


https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=c46efd2c-870a-4a54-bad3-59b0f12ae2bd

gamunubbtest@gmail.com

 https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=543d6619-b586-43ad-8305-33680bdb094a

jaujero@qatarairways.com.qa

cpchangetestga@gmail.com

For Followings  5 cases it was ​trying to Sync other day of created date and it is validating to sync same day and fix has been done in UAT and will be promoted in next QLAS Promote.




ARQ000D


FRQ005Y


VNQ0046


MXQ0005 


INQ00X7



177757
CP change not Syncing when Company has Workerdeal+BB SME

BUG 150542_PA added from employee list

162781 BB-LOCAL | Portal Regression Issue | Dupe Nomination

pkg_incentive_20.Incentive_BB_search_pr


Timestamp: 2022-03-21 18:20:02,049                 Message: EXCEPTION Method :QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.EnroleSMECorporate                Severity:FATAL                Machine:QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.EnroleSMECorporate(:0)                Process Name:QR.Framework.Logging.QRLogger [(null)]                Thread Id:[197]                Exception: QR.Framework.ProxyManager.WebApiProxyResponseException: A InternalServerError (500) http exception occured. See Content for response body.
   at QR.Framework.ProxyManager.ClientBase.EnsureSuccess(HttpResponseMessage response)
   at QR.NGLMS.MemberMgmt.Api.Clients.MemberMgmtClient.EnrolCorporate(EnrolCorporateMemberRequest objCorporateMember)
   at QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.EnroleSMECorporate(ServiceRequest objRequest)
                UserName: NT AUTHORITY\SYSTEM                Method:EnroleSMECorporate                Identity:                Logger:QR.Framework.Logging.QRLogger
Timestamp: 2022-03-21 18:20:02,057                 Message: UpdateSMEServiceRequest Finally Start                Severity:INFO                 Machine:QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.EnroleSMECorporate(:0)                Process Name:QR.Framework.Logging.QRLogger [(null)]                Thread Id:[197]                Exception:                 UserName: NT AUTHORITY\SYSTEM                Method:EnroleSMECorporate                Identity:                Logger:QR.Framework.Logging.QRLogger


Timestamp: 2022-03-21 19:00:06,089                 Message: EXCEPTION Method :QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.EnroleSMECorporate                Severity:FATAL                Machine:QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.EnroleSMECorporate(:0)                Process Name:QR.Framework.Logging.QRLogger [(null)]                Thread Id:[4]                Exception: QR.Framework.ProxyManager.WebApiProxyResponseException: A InternalServerError (500) http exception occured. See Content for response body.
   at QR.Framework.ProxyManager.ClientBase.EnsureSuccess(HttpResponseMessage response)
   at QR.NGLMS.MemberMgmt.Api.Clients.MemberMgmtClient.EnrolCorporate(EnrolCorporateMemberRequest objCorporateMember)
   at QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.EnroleSMECorporate(ServiceRequest objRequest)




INQ00XI Email Format Issue

shubham+1@leverageedu.com

USQ0133  Internal Server Error
 


500  Interna; Server

FRQ0062
 
ARQ000D

Sync Date Issue CP_ENRLDATE_RQD
 
FRQ005Y CP_ENRLDATE_RQD
 
VNQ0046   CP_ENRLDATE_RQD
 
MXQ0005 CP_ENRLDATE_RQD

INQ00X7 CP_ENRLDATE_RQD
 


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_releaseProgress?_a=release-pipeline-progress&releaseId=5339

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=cbb3aeaa-1ec2-4665-af0a-4c77f7ba9353

\\dohqdglx03\Galaxy_Uat\ApiServices\SME\EmailTemplates

PAAdminVerifyEmailTemplate
SMEAdminVerifyEmailForEmailIDChange
SMEAdminVerifyEmailTemplate

Saurav.Suman@itcinfotech.com


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_git/CarbonOffset


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_releaseProgress?_a=release-environment-logs&releaseId=5156&environmentId=12182

162781 Portal Regression Issue | Dupe Nomination

QR.GALAXY.CarbonOffset.InProc

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_build/results?buildId=41533&view=results

QAC2C
59863 Reset Main  Agreement - Before fare sheet generation 

Reset agreement will change status to initial , do you want to continue “ Y

VerifyPASyncQLASProfile

mohan4951141@gmail.com

Appreciate everyone involved in carbon Off set project where they achieved lot in a short period  even working on week ends.

Test OTP EMAIL for BB

Apreciate all once involved in carbon Off set they achieved lot in a short period.
jgaujero@yahoo.com

Q-rewards crediting for BB local/global CHD/INFT TKT's


https://www.qatarairways.com/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26c002e635-911f-4744-a347-b2b9996fb425


NCP_NUMR_OF_TA

curl -X POST --header 'Accept: application/json' 'http://dohqdglx04/Galaxy/ApiServices/SME/qapi/SME/RemoveTravelAgent?membershipNumber=INCBG&ticketingAgentId=9455&contactDetailsId=38277'


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/158867

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=6ab65fb3-d171-441d-a575-4baf0799c2b7


https://aempreprod.qatarairways.com.qa/content/global/en/corporate-travel/loginpage.html?activityCode=SME



Timestamp: 2022-02-24 17:28:55,028                 Message: Proxy Helper returned a proxy with url http://galaxystage.qatarairways.com.qa/Galaxy/ApiServices/AccountManagement/ for type QR.GALAXY.AccountManagement.Api.Clients.AccountManagementClient                Severity:INFO                 Machine:QR.Framework.ProxyManager.APIProxyHelper.Get(:0)                Process Name:QR.Framework.Logging.QRLogger [(null)]                Thread Id:[6]                Exception:                 UserName: IIS APPPOOL\Selling                Method:Get                Identity:                Logger:QR.Framework.Logging.QRLogger
Timestamp: 2022-02-24 17:28:55,090                 Message: Input for QLASEnrol Corporate:
<EnrolCorporateMemberRequest xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/QR.NGLMS.MemberMgmt.Api.Models"><Address1>Addrss1</Address1><Address2>Address2</Address2><Address3>Address3</Address3><AddressForCommunication>Y</AddressForCommunication><AddressType>OFC</AddressType><AddressValid>Y</AddressValid><City>AGR</City><CommunicationDetails><QBizCommunication><ActionMode i:nil="true" /><CallingCode>+91</CallingCode><CountryCode>IN</CountryCode><IsPhoneNumberChanged>false</IsPhoneNumberChanged><PhoneNumber>56666</PhoneNumber><PhoneType>CEL</PhoneType><Preferred>Y</Preferred><Valid>Y</Valid></QBizCommunication></CommunicationDetails><CompanyCode>R100000</CompanyCode><CompanyEmailId>preprodta1@gmail.com</CompanyEmailId><CompanyName>Lead Test for TA</CompanyName><ContactType>SMEADMIN</ContactType><Country>IN</Country><CustomerReference>R100000</CustomerReference><CustomerStatus>ACTIVE</CustomerStatus><DealCode>INC8H</DealCode><EffectiveFrom>2022-02-01T00:00:00</EffectiveFrom><EffectiveTo>2023-01-31T00:00:00</EffectiveTo><EnrollmentDate>2022-02-21T10:44:50.4772271+03:00</EnrollmentDate><FAX i:nil="true" /><FAXCountryCode i:nil="true" /><MemberCardName i:nil="true" /><OLDFFPNumber i:nil="true" /><POBox i:nil="true" /><PassortNumber i:nil="true" /><PassportExpiry>0001-01-01T00:00:00</PassportExpiry><PassportIssueCountry i:nil="true" /><Phone1 i:nil="true" /><Phone2 i:nil="true" /><PostalOrZipcode i:nil="true" /><ProfileReferencekey>27c9bc83-7858-438a-a2b1-5f870548419f</ProfileReferencekey><ProgramCode>NCP</ProgramCode><PromoCode i:nil="true" /><State i:nil="true" /><TierCode>NEL</TierCode><TravelCoOrdinators><QBIZTravelCoordinator><ActionMode>I</ActionMode><DOB i:nil="true" /><Department i:nil="true" /><EmailId>preprodta@gmail.com</EmailId><FirstName>Gamunu</FirstName><Gender i:nil="true" /><IDCardNumber i:nil="true" /><InactivateDate>0001-01-01T00:00:00</InactivateDate><InactivatedBy i:nil="true" /><IsEmailIdChanged>false</IsEmailIdChanged><JobTitle i:nil="true" /><LastName>TAPreprod</LastName><MiddleName i:nil="true" /><MobileCallingCode>+1</MobileCallingCode><MobileCountryCode>AG</MobileCountryCode><MobileNumber>3433343</MobileNumber><Nationality i:nil="true" /><PassportNumber i:nil="true" /><PhoneNumber1 i:nil="true" /><PhoneNumber2 i:nil="true" /><ReasonForInactivation i:nil="true" /><TVCReferenceKey>27c9bc83-7858-438a-a2b1-5f870548419f</TVCReferenceKey><Title>BRIG</Title><TravelCoOrdinatorType>SMEADMIN</TravelCoOrdinatorType><joiningDate>0001-01-01T00:00:00</joiningDate></QBIZTravelCoordinator></TravelCoOrdinators><channel>WEB</channel></EnrolCorporateMemberRequest>                Severity:INFO                 Machine:QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.EnroleNCPCorporate(:0)                Process Name:QR.Framework.Logging.QRLogger [(null)]                Thread Id:[6]                Exception:                 UserName: IIS APPPOOL\Selling                Method:EnroleNCPCorporate                Identity:                Logger:QR.Framework.Logging.QRLogger
Timestamp: 2022-02-24 17:28:55,106                 Message: Proxy Helper returned a proxy with url http://swdohd2tffp0003/QLAS/ApiServices/MemberMgmt/ for type QR.NGLMS.MemberMgmt.Api.Clients.MemberMgmtClient                Severity:INFO                 Machine:QR.Framework.ProxyManager.APIProxyHelper.Get(:0)                Process Name:QR.Framework.Logging.QRLogger [(null)]                Thread Id:[6]                Exception:                 UserName: IIS APPPOOL\Selling                Method:Get                Identity:                Logger:QR.Framework.Logging.QRLogger
Timestamp: 2022-02-24 17:28:55,184                 Message: EnroleSMECorporate Exception Found                Severity:INFO                 Machine:QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.EnroleNCPCorporate(:0)                Process Name:QR.Framework.Logging.QRLogger [(null)]                Thread Id:[6]                Exception:                 UserName: IIS APPPOOL\Selling                Method:EnroleNCPCorporate                Identity:                Logger:QR.Framework.Logging.QRLogger
Timestamp: 2022-02-24 17:28:55,200                 Message: EXCEPTION Method :QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.EnroleNCPCorporate                Severity:FATAL                Machine:QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.EnroleNCPCorporate(:0)                Process Name:QR.Framework.Logging.QRLogger [(null)]                Thread Id:[6]                Exception: QR.Framework.ProxyManager.WebApiProxyResponseException: A Unauthorized (401) http exception occured. See Content for response body.
   at QR.Framework.ProxyManager.ClientBase.EnsureSuccess(HttpResponseMessage response)
   at QR.NGLMS.MemberMgmt.Api.Clients.MemberMgmtClient.EnrolCorporate(EnrolCorporateMemberRequest objCorporateMember)
   at QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.EnroleNCPCorporate(ServiceRequest objRequest)
                UserName: IIS APPPOOL\Selling                Method:EnroleNCPCorporate                Identity:                Logger:QR.Framework.Logging.QRLogger
Timestamp: 2022-02-24 17:28:55,200                 Message: UpdateSMEServiceRequest Finally Start                Severity:INFO                 Machine:QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.EnroleNCPCorporate(:0)                Process Name:QR.Framework.Logging.QRLogger [(null)]                Thread Id:[6]                Exception:                 UserName: IIS APPPOOL\Selling                Method:EnroleNCPCorporate                Identity:                Logger:QR.Framework.Logging.QRLogger
Timestamp: 2022-02-24 17:28:55,215                 Message: UpdateSMEServiceRequest Response:
<QlasResponse xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/QR.GALAXY.AccountManagement.Api.Models"><Action i:nil="true" /><CurrentTier i:nil="true" /><Errors xmlns:d2p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays"><d2p1:string>A Unauthorized (401) http exception occured. See Content for response body.:EnroleSMECorporate TARGETSYSTEMERROR</d2p1:string></Errors><FFPNumber i:nil="true" /><ProfileReferencekey>27c9bc83-7858-438a-a2b1-5f870548419f</ProfileReferencekey><Status>false</Status><ValidationErrors xmlns:d2p1="http://schemas.datacontract.org/2004/07/QR.Framework.Common" i:nil="true" /><profileDtls i:nil="true" /></QlasResponse>                Severity:INFO                 Machine:QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.EnroleNCPCorporate(:0)                Process Name:QR.Framework.Logging.QRLogger [(null)]                Thread Id:[6]                Exception:                 UserName: IIS APPPOOL\Sellin



 \\dohqdglx03\

\\dohqdglx04

\\SWDOHD2TGLX0004

http://swdohd2tffp0003/QLAS/ApiServices/MemberMgmt

A Unauthorized (401) http exception occured. See Content for response body.:EnroleSMECorporate TARGETSYSTEMERROR


TA Preprod
socialmediawman@gmail.com

Qatar@123




SELECT    CD.First_Name , CD.Last_Name   , LH.LEAD_SUBJECT AS Company_Name , CC.COMMUNICATION_VALUE AS CPEmail,CA.Country_Code 
FROM  LEAD_HEADER LH 
INNER JOIN Lead_Contacts  LC ON LH.LEAD_HEADER_ID = LC.LEAD_HEADER_ID  
INNER JOIN CONTACT_DETAILS CD ON LC.CONTACT_DETAIL_ID = CD.CONTACT_DETAIL_ID 
INNER JOIN CONTACT_COMMUNICATION  CC ON CD.CONTACT_DETAIL_ID  = CC.CONTACT_DETAIL_ID   
INNER JOIN Customer_Address CA  ON LH.Customer_Profile_Id   = CA.CUSTOMER_PROFILE_ID

WHERE LH.Sales_Product_Code ='BEYONDBUS' AND CD.Contact_Type  = 'SMEADMIN' AND CC.COMMUNICATION_TYPE ='EMAIL'  AND LH.STATUS  ='WON'  AND CA.ADDRESS_TYPE = 'LOCATION'

ORDER BY LH.LEAD_HEADER_ID  DESC 




https://aempreprod.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=NCP%2627c9bc83-7858-438a-a2b1-5f870548419f


https://aempreprod.qatarairways.com.qa/en/corporate-travel/join-now.html

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_wiki/wikis/Galaxy_GlobalSales.wiki/3786/Vacation-Planner

preprodta@gmail.com

INC8H

https://aempreprod.qatarairways.com.qa/content/global/en/corporate-travel/loginpage.html?activityCode=SME



Nominate Travel agent admin
https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/129890 

Delete TA agent 
https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/129571

Option to re-trigger TA email verification
https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/97216

Sending verification email to Travel agent email 
https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/94400

Travel agent admin portal maximum allowable 
https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/96613

Sending Welcome email to Travel agent admin having more than one corporate 
https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/150313

Sync Ticket agent details to QLAS
https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/94805


Adding ticket agent admin email id in incentive management against the ticket agent 
https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/94404




======


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/129890


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/129571


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/97216


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/94400


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/96613


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/150313


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/94805


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/94404


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/129890


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/94400


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/129890





https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_wiki/wikis/Galaxy_GlobalSales.wiki/3786/Vacation-Planner


https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/QLAS/_git/QLAS_API/pullrequest/27497?_a=overview


globalqtest@gmail.com
                           
                           INSERT INTO gen_error_code (module_code, 
                           error_code, 
                           error_warning_ind, 
                           error_description, 
                           created_by, 
                           created_date, 
                           last_modified_by, 
                           last_modified_date, 
                           subscriber_code)
select module_code, 
                           'SME_REG10075', 
                           error_warning_ind, 
                           'Company Principal or Program Admin cant be a Travel Agent for the given Email', 
                           created_by, 
                           created_date, 
                           last_modified_by, 
                           last_modified_date, 
                           subscriber_code from  gen_error_code  WHERE ERROR_CODE ='LDMGT067' ;
                           
                           
                            INSERT INTO gen_error_code (module_code, 
                           error_code, 
                           error_warning_ind, 
                           error_description, 
                           created_by, 
                           created_date, 
                           last_modified_by, 
                           last_modified_date, 
                           subscriber_code)
select module_code, 
                           'SME_REG10076', 
                           error_warning_ind, 
                           'Email is associated with a different IATA Number', 
                           created_by, 
                           created_date, 
                           last_modified_by, 
                           last_modified_date, 
                           subscriber_code from  gen_error_code  WHERE ERROR_CODE ='LDMGT067' ;
                           
                           
                            INSERT INTO gen_error_code (module_code, 
                           error_code, 
                           error_warning_ind, 
                           error_description, 
                           created_by, 
                           created_date, 
                           last_modified_by, 
                           last_modified_date, 
                           subscriber_code)
select module_code, 
                           'SME_REG10077', 
                           error_warning_ind, 
                           'Travel Agent is already active', 
                           created_by, 
                           created_date, 
                           last_modified_by, 
                           last_modified_date, 
                           subscriber_code from  gen_error_code  WHERE ERROR_CODE ='LDMGT067' ;
                           




NCP_NUMR_OF_TA
INSERT INTO SME_STKHOLDER_COMN( stkholder_comn_id,
                               email_type, 
                               subject, 
                               to_list, 
                               cc_list, 
                               active, 
                               created_by, 
                               created_date, 
                               last_modified_by, 
                               last_modified_date)VALUES(6,'TAVFY','Your Beyond Business by Qatar Airways Travel Agent account is ready for you ','gamunu@johnkeellsit.com;pkarnam@qatarairways.com.qa','gamunu@johnkeellsit.com;pkarnam@qatarairways.com.qa' ,'Y','36003',sysdate,'36003',sysdate);
         


INC_AGENT_PORTAL_ACCESS

"ACTIONED_USER" VARCHAR2(100), 
	"PROFILE_REF_KEY" VARCHAR2(50), 

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_wiki/wikis/Galaxy_GlobalSales.wiki/3786/Vacation-Planner

  "customerProfileId": "135526837",

  "profileGuiId": "519eb92e-6f9a-40b9-ac33-7389fae4b7ef",

  "employeeDetailsVO": {

     "title": "mr",

    "firstName": "test",

    "lastName": "test",

    "middleName": "test",

    "dob": "2022-02-10T13:13:11.902Z",

    "gender": "MALE",

    "profileGuid": "519eb92e-6f9a-40b9-ac33-7389fae4b7ef",

    "ffpNumber": "180013298"

  },

  "token": "8BMNNNm4Sfd620QwYZTVv26hq/HURvsYZ+tCEc4CjUM=",

  "lastModifiedDate": "10/01/2022 12:22:22",

   "uniqueTransactionId": "1qmlk32e60w2y-14263o60jgax7",

    "memberTierBenefitDtlId": 0,

  "benefitCode": "BEYONDBUS"


}

 

<ContactDetailsRequest xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/QR.GALAXY.SME.DTO"><Action xmlns="http://schemas.datacontract.org/2004/07/Qraft.Common">U</Action><ValidationErrors i:nil="true" xmlns="http://schemas.datacontract.org/2004/07/Qraft.Common" /><EmailID i:nil="true" /><FFPNumber i:nil="true" /><FirstName i:nil="true" /><LastName i:nil="true" /><PageNumber>1</PageNumber><PageSize>999999999</PageSize><PassportNumber i:nil="true" /><ProductCode>BEYONDBUS</ProductCode><ValidationCode>519eb92e-6f9a-40b9-ac33-7389fae4b7ef</ValidationCode></ContactDetailsRequest>

Authorization


SubmitRetroClaim
UpdateContactDetails
UploadListOfEmployeeExcel
FatchPassportDetailStatus
https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=5a11727c-8ef6-49d7-a7bf-b7bc59ca0649
jaujero@qatarairways.com.qa
mcaringal@qatarairways.com.qa


dohqdglx03

2022-02-06 12:23:52.9402 [8] INFO Inside Persistence 
2022-02-06 12:23:52.9710 [8] TRACE CorporateProfileId : 135526834 
2022-02-06 12:23:52.9866 [8] INFO Inside Persistence 
2022-02-06 12:23:53.0491 [8] TRACE CorporateUserLinkId : 1387 
2022-02-06 12:23:53.1589 [8] INFO Inside Persistence 
2022-02-06 12:23:53.2678 [8] TRACE number Of Corporates for travel Agent : 7 
2022-02-06 12:23:53.2678 [8] INFO  PreEnrol Program CodeNCP 
2022-02-06 12:23:53.2835 [8] INFO  PreEnrol emailIdGAMUNUTATEST1@GMAIL.COM 
2022-02-06 12:23:53.2835 [8] INFO  PreEnrol ActivityType TAADMMUL 

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%267f12caa5-3a7f-4433-9a89-c4dda6a21235
  

pkarnam@qatarairways.com.qa

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%2664e6873b-17db-4b3c-a90d-be3b274e3309


jaujero@qatarairways.com.qa

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%264b1b89ee-6569-445f-9b57-d902ba910a7f

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%265a86b19f-e05b-42bd-a1c8-6a358f230fb3

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26f631a32b-c608-4beb-b798-175b37d1cb51

Timestamp: 2022-02-03 08:46:28,017                 Thread Id:[166]                Message: EXCEPTION Method :QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.AddTravelCoOrdinator                Severity:FATAL                Machine:QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.AddTravelCoOrdinator(:0)                Process Name:QR.Framework.Logging.QRLogger [(null)]                Exception: QR.Framework.ProxyManager.WebApiProxyResponseException: A Unauthorized (401) http exception occured. See Content for response body.
   at QR.Framework.ProxyManager.ClientBase.EnsureSuccess(HttpResponseMessage response)
   at QR.NGLMS.MemberMgmt.Api.Clients.MemberMgmtClient.AddTravelCoOrdinator(String channel, String profileRefernceKey, QBIZTravelCoordinator travelCoOrdinator)
   at QR.GALAXY.ExternalServiceInterface.Services.ModuleServiceFactory.SME.QLAS.AddTravelCoOrdinator(ServiceRequest objRequest)
                UserName: IIS APPPOOL\DefaultAppPool                Method:AddTravelCoOrdinator                Identity:                Logger:QR.Framework.Logging.QRLogger
Timestamp: 2022-02-03 08:46:28,032                 Thread Id:[166]                Message: Proxy Helper returned a proxy with url http://galaxyuat.qatarairways.com.qa/Galaxy/ApiServices/SME/ for type QR.GALAXY.SME.Api.Clients.SMEClient                Severity:INFO                 Machine:QR.Framework.ProxyManager.APIProxyHelper.Get(:0)                Process Name:QR.Framework.Logging.QRLogger [(null)]                Exception:                 UserName: IIS APPPOOL\DefaultAppPool                Method:Get                Identity:                Logger:QR.Framework.Logging.QRLogger



https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26ad6dd11f-4c60-4668-8a48-e93c68b78a36

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26976d792b-d6fa-4531-a32f-be2326b7bb5b

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/loginpage.html?activityCode=SME


https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%2690e910ce-f719-4938-bca4-d73186e048c8

{"status":false,"errors":[{"errorCode":"SME_REG10077","errorMessage":"Travel Agent is already active"}],"templateRequest":{"notfnType":null,"sourceType":null,"sourceRef":null,"sourceCtgry":null,"isManualProcess":false,"action":"U","validationErrors":null}}


  NCP_NUMR_OF_TA
Select *from service_log_hdr slh where slh.service_log_config_id=944 order by 1 desc
https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%2668919168-6bc6-4d27-ba29-6b3e2cac4a5b

\\dohqdglx03\

\\SWDOHD2TGLX0004

\\swdohd2tffp0001\QLAS\ApiServices\MemberMgmt\bin


 https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26afca7dab-f67d-459a-bbf5-eab69b570367

 QR.GALAXY.ServicesRef.ExternalServiceInterfaceSvc.dll

QR.GALAXY.ServicesRef.MemberMgmtAPI.dll

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26a9d93b10-7b61-4905-8cd3-1dc93fef4b6a



 022-01-31 10:14:25.0783 [155] INFO Started Processing Request~TrxId:0383cef9-906b-45a2-a3b8-91b34b5d26f4~/QLAS/ApiServices/MemberMgmt/qapi/MemberMgmt/AddTravelCoOrdinator?channel=WEB&profileRefernceKey=f593aa92-32e2-4601-b3eb-01d6a05dbea2 
2022-01-31 10:14:25.0939 [155] INFO Entering Security OWIN  
2022-01-31 10:14:25.1252 [155] WARN Session timedout~TrxId:0383cef9-906b-45a2-a3b8-91b34b5d26f4 System.IdentityModel.SignatureVerificationFailedException: IDX10503: Signature validation failed. Keys tried: 'System.IdentityModel.Tokens.InMemorySymmetricSecurityKey
'.
Exceptions caught:
 ''.
token: '{"typ":"JWT","alg":"HS256"}.{"unique_name":"JOBUSER","context":"{\"UserName\":\"JOBUSER\",\"AppSessionID\":\"653b6f76b3414c0ea21aa8e56094d2f1\",\"UserType\":\"System\",\"UserFullName\":\"JOB USER\",\"ApplicationCode\":\"GALAXY\",\"LocationCode\":null,\"SessionTimeout\":180,\"LastLoginDate\":\"0001-01-01T00:00:00\",\"Roles\":\"JOB_USER_ROLE\",\"OTPGenerated\":false,\"AppComponentDetails\":null,\"ClientContext\":[{\"Key\":\"ClientIP\",\"Value\":\"\",\"KeyGroup\":null,\"isDefault\":null},{\"Key\":\"AlternateKey\",\"Value\":\"QLAS_480\",\"KeyGroup\":null,\"isDefault\":null}],\"TrxID\":\"28b7703a-4e69-4c59-8756-1660f98b5027\",\"Token\":null}","iss":"http://localhost:787/","aud":"653b6f76b3414c0ea21aa8e56094d2f1","exp":1643642064,"nbf":1643613264}
RawData: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1bmlxdWVfbmFtZSI6IkpPQlVTRVIiLCJjb250ZXh0Ijoie1wiVXNlck5hbWVcIjpcIkpPQlVTRVJcIixcIkFwcFNlc3Npb25JRFwiOlwiNjUzYjZmNzZiMzQxNGMwZWEyMWFhOGU1NjA5NGQyZjFcIixcIlVzZXJUeXBlXCI6XCJTeXN0ZW1cIixcIlVzZXJGdWxsTmFtZVwiOlwiSk9CIFVTRVJcIixcIkFwcGxpY2F0aW9uQ29kZVwiOlwiR0FMQVhZXCIsXCJMb2NhdGlvbkNvZGVcIjpudWxsLFwiU2Vzc2lvblRpbWVvdXRcIjoxODAsXCJMYXN0TG9naW5EYXRlXCI6XCIwMDAxLTAxLTAxVDAwOjAwOjAwXCIsXCJSb2xlc1wiOlwiSk9CX1VTRVJfUk9MRVwiLFwiT1RQR2VuZXJhdGVkXCI6ZmFsc2UsXCJBcHBDb21wb25lbnREZXRhaWxzXCI6bnVsbCxcIkNsaWVudENvbnRleHRcIjpbe1wiS2V5XCI6XCJDbGllbnRJUFwiLFwiVmFsdWVcIjpcIlwiLFwiS2V5R3JvdXBcIjpudWxsLFwiaXNEZWZhdWx0XCI6bnVsbH0se1wiS2V5XCI6XCJBbHRlcm5hdGVLZXlcIixcIlZhbHVlXCI6XCJRTEFTXzQ4MFwiLFwiS2V5R3JvdXBcIjpudWxsLFwiaXNEZWZhdWx0XCI6bnVsbH1dLFwiVHJ4SURcIjpcIjI4Yjc3MDNhLTRlNjktNGM1OS04NzU2LTE2NjBmOThiNTAyN1wiLFwiVG9rZW5cIjpudWxsfSIsImlzcyI6Imh0dHA6Ly9sb2NhbGhvc3Q6Nzg3LyIsImF1ZCI6IjY1M2I2Zjc2YjM0MTRjMGVhMjFhYThlNTYwOTRkMmYxIiwiZXhwIjoxNjQzNjQyMDY0LCJuYmYiOjE2NDM2MTMyNjR9.Nd46qWL5j7dURpZ5CCWT8pxqlmtVfRghJlgEqdnZte0'
   at System.IdentityModel.Tokens.JwtSecurityTokenHandler.ValidateSignature(String token, TokenValidationParameters validationParameters)
   at System.IdentityModel.Tokens.JwtSecurityTokenHandler.ValidateToken(String securityToken, TokenValidationParameters validationParameters, SecurityToken& validatedToken)


 /Galaxy/ApiServices/SME/qapi/SME/LogVerifyEmailToQueue?VerificationCode=TA%26d6f5ca67-d57d-4fea-aa50-35bef7c90da3

        POST /qapi/SME/SaveTravelAgentDetail
                               
SME_REG10075   Company Principal or Program Admin cant be a Travel Agent for the given Email 
SME_REG10076   Email is associated with a different IATA Number
SME_REG10077   Travel Agent is already active



https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=0e51d3d1-9b60-4462-985e-5e69f57a9d1e

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26d6f5ca67-d57d-4fea-aa50-35bef7c90da3

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%267297119e-6f7a-4930-9d69-67749a00c976

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%2651896b93-badd-4397-8a2b-414c893d790e

Company Principal or Program Admin cant be a Travel Agent for the given Email  SME_REG10075
SME_REG10075

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%267297119e-6f7a-4930-9d69-67749a00c976


SYNC_INPROG
EMAIL_VERIFY
SYNCED

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26f005cc9e-3c7b-4fe5-aaaf-4711b5e5579e

curl -X POST --header 'Accept: application/json' 'http://dohqdglx03/Galaxy/ApiServices/SME/qapi/SME/RetriggerTAEmail?ticketingAgentId=12071&contactDetailsId=38990'



https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26d8edf99d-c814-4b23-b7ad-897a7ad5b5f0

berry_achieve@outlook.com

berry_advance@outlook.com
https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%262cb331cc-9023-44f8-b0de-1988bd1ed181

berry_accelerate@outlook.com

https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_apps/hub/ms-devlabs.team-retrospectives.home


arvy0718@gmail.com

Email ID conflicts with another profile in the system, please provide a unique email ID

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26134eeef8-805e-481e-83f7-35a886b90867

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26aad579d6-82be-420f-8a2d-675a427641bd

gamunuuattest3@gmail.com


User Name : ascenttest01@outlook.com

Password : Qatar@123


curl -X GET --header 'Accept: application/json' 'http://dohqdglx03/Galaxy/ApiServices/IncentiveManagement/qapi/IncentiveManagement/GetTravelAgents?incHdrId=43833&addendumId=0'
 
{
    "ticketingAgentId": "9449",
    "iataNumber": "1430009",
    "iataName": "AYUSHI AIR TRAVELS",
    "firstName": "Gamunu",
    "lastName": "Amunugama",
    "location": null,
    "email": "berweltest01@berryjoe.com",
    "displayStatus": "Verified",
    "status": "Verified",
    "activeFlag": "Yes",
    "contactDetailId": null,
    "verifiedDate": "12/5/2021 1:46:57 PM"
  }

6f990a0d-0855-4738-8fc1-73df00bdcfb9

etchCompanyDetailsandTA

ARVY0718@GMAIL.COM
Deal code: QAC2E

022-01-04 14:30:54.3722 [155] TRACE User  ID : 11596530 
2022-01-04 14:30:54.3722 [155] INFO Inside Persistence 
2022-01-04 14:30:54.3872 [155] TRACE CorporateUserLinkId : 1186 


http://dohqdglx05/Galaxy/ApiServices/SME/swagger/ui/index#/

http://dohqdglx03/Galaxy/ApiServices/SME/swagger/ui/index#!

ccd40411-8361-4190-8aae-8ebf5d860ecc


berry_accelerate@outlook.com  USC2F

berry_advance@outlook.com   USC2G

berry_achieve@outlook.com  USC2H


http://dohqdglx03/Galaxy/ApiServices/SME/swagger/ui/index#!/SME/SME_FetchIATADetails


http://dohqdglx03/Galaxy/ApiServices/SME/swagger/ui/index#!/SME/SME_FetchMemberDetails

http://dohqdglx03/Galaxy/ApiServices/SME/swagger/ui/index#!/SME/SME_SaveTravelAgentDetails


https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%262c73ec72-759f-46ff-aa96-56907fb0835a

https://apc01.safelinks.protection.outlook.com/?url=http%3A%2F%2Faemuat.qatarairways.com.qa%2Fcontent%2Fglobal%2Fen%2Fcorporate-travel%2Fjoin-now-verification.html%3Fvid%3DTA%25262c73ec72-759f-46ff-aa96-56907fb0835a&data=04%7C01%7C%7Ccd2cde5d807542e2832108d9d4d74307%7C9d95cde8c4ec4b9c8ee2249d44b79acf%7C0%7C0%7C637774843283888098%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=oyQrec1QHljvksHNs9kgLx8pf5o%2BaYeYBNAi%2BGucYyo%3D&reserved=0
travelagenttest2@gmail.com

(SELECT * FROM  ( SELECT MSD.DESCRIPTION FROM INC_HDR IH ,Svc_Trx_Task_Plan TP , MST_CODE_DTL MSD

WHERE IH.Activity_Id  = TP.TRX_DTL_ID AND  IH.STATUS ='TERMINATED' AND IH.INC_HDR_ID = hdr.inc_hdr_id AND MSD.CODE = TP.Remarks   ) WHERE rownum =1)   AS TerminateReason


"activityCode": "TAADMINWEL",


gamunutatest1@gmail.com  INCBG  INCBH


https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26a9ef2022-8150-4f97-8597-1c2b5fedbc58


gamunutatest@gmail.com

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26a9ef2022-8150-4f97-8597-1c2b5fedbc58


https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26a9ef2022-8150-4f97-8597-1c2b5fedbc58

berry_elevate@outlook.com


testaem6.5@bb.com.us
cthumati@virtusa.com

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=a58c18b6-e9b9-422e-80ad-2abd6b7c3c8b

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=6d442546-ca97-4955-99ea-3c4aa9b83afe

143154  Welcome Email Issue not coming when add travel coordinator

gamunuta1@gmail.com

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=cb4d9920-87e6-4bf8-a87c-0c2763c9d881

pkg_incentive_comp_pkg.Retro_data_copy_pr

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/reset-password.html?activityCode=SME&token=TJYY5214887382K79478T43338KD199OX99&platform=QLAS

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26d16af996-0e8e-4a2f-8295-d9ada83c3faf


https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%265d24ffad-5be1-40ed-a913-73808a208c8e


gamunuta@gmail.com

vbalasaria@hobbinternational.com 


gamunu@johnkeellsit.com

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/reset-password.html?activityCode=SME&token=N2T50E04192850U825A226D2AF26003N52N&platform=QLAS


https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%2692d9b392-e88c-4605-b2a5-183d45d237d0


https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26fa9a6cb6-5569-47a2-b1f5-4d6f958f688f



https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%265643dbd8-3f47-4150-9955-486c9afe92b7

E_MENRL_AD_5

E_MENRL_PSD_20

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/join-now-verification.html?vid=TA%26f5da3f66-e2ba-4481-b619-6aeac2b89372
gamunu@johnkeellsit.com