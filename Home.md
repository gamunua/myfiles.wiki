<EnrolCorporateMemberRequest xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/QR.NGLMS.MemberMgmt.Api.Models"><Address1>Tower1</Address1><Address2>Tower2</Address2><Address3>Tower3</Address3><AddressForCommunication>Y</AddressForCommunication><AddressType>OFC</AddressType><AddressValid>Y</AddressValid><City>MAA</City><CommunicationDetails><QBizCommunication><ActionMode i:nil="true" /><CallingCode>91</CallingCode><CountryCode>IN</CountryCode><IsPhoneNumberChanged>false</IsPhoneNumberChanged><PhoneNumber>6565656566</PhoneNumber><PhoneType>CEL</PhoneType><Preferred>Y</Preferred><Valid>Y</Valid></QBizCommunication></CommunicationDetails><CompanyCode>WELCOM00912</CompanyCode><CompanyEmailId i:nil="true" /><CompanyName>Welcome Email Dec02</CompanyName><ContactType>SMEADMIN</ContactType><Country>IN</Country><CustomerReference>WELCOM00912</CustomerReference><CustomerStatus i:nil="true" /><DealCode>INQ002C</DealCode><EffectiveFrom>0001-01-01T00:00:00</EffectiveFrom><EffectiveTo>0001-01-01T00:00:00</EffectiveTo><EnrollmentDate>2021-12-02T15:03:05.0160124+03:00</EnrollmentDate><FAX i:nil="true" /><FAXCountryCode i:nil="true" /><MemberCardName i:nil="true" /><OLDFFPNumber i:nil="true" /><POBox i:nil="true" /><PassortNumber i:nil="true" /><PassportExpiry>0001-01-01T00:00:00</PassportExpiry><PassportIssueCountry i:nil="true" /><Phone1 i:nil="true" /><Phone2 i:nil="true" /><PostalOrZipcode>45454545</PostalOrZipcode><ProfileReferencekey>030c9112-f9bf-4c5e-9cc4-33716966c7ee</ProfileReferencekey><ProgramCode>QRBB</ProgramCode><PromoCode i:nil="true" /><State i:nil="true" /><TierCode i:nil="true" /><TravelCoOrdinators><QBIZTravelCoordinator><ActionMode>I</ActionMode><DOB i:nil="true" /><Department i:nil="true" /><EmailId>bbsme001@berryjoe.com</EmailId><FirstName>Berry</FirstName><Gender i:nil="true" /><IDCardNumber i:nil="true" /><InactivateDate>0001-01-01T00:00:00</InactivateDate><InactivatedBy i:nil="true" /><IsEmailIdChanged>false</IsEmailIdChanged><JobTitle i:nil="true" /><LastName>Joe</LastName><MiddleName i:nil="true" /><MobileCallingCode>91</MobileCallingCode><MobileCountryCode>IN</MobileCountryCode><MobileNumber>878787878874</MobileNumber><Nationality i:nil="true" /><PassportNumber i:nil="true" /><PhoneNumber1 i:nil="true" /><PhoneNumber2 i:nil="true" /><ReasonForInactivation i:nil="true" /><TVCReferenceKey>a30fb48a-9a9a-497b-b98b-9bbe8c7e3ab4</TVCReferenceKey><Title>MR</Title><TravelCoOrdinatorType>SMEADMIN</TravelCoOrdinatorType><joiningDate>0001-01-01T00:00:00</joiningDate></QBIZTravelCoordinator></TravelCoOrdinators><channel>WEB</channel></EnrolCorporateMemberRequest> 






{"ProgramCode":"QRBB","CompanyCode":"WELCOM00912","CompanyName":"Welcome Email Dec02","CustomerReference":"WELCOM00912","CustomerStatus":null,"DealCode":"INQ002C","channel":"WEB","CompanyEmailId":null,"MemberCardName":null,"ProfileReferencekey":"030c9112-f9bf-4c5e-9cc4-33716966c7ee","ContactType":"SMEADMIN","AddressValid":"Y","AddressForCommunication":"Y","AddressType":"OFC","Address1":"Tower1","Address2":"Tower2","Address3":"Tower3","City":"MAA","State":null,"Country":"IN","POBox":null,"PostalOrZipcode":"45454545","Phone1":null,"Phone2":null,"FAX":null,"FAXCountryCode":null,"EnrollmentDate":"2021-12-02T15:03:05.0160124+03:00","EffectiveFrom":"0001-01-01T00:00:00","EffectiveTo":"0001-01-01T00:00:00","PassortNumber":null,"PassportExpiry":"0001-01-01T00:00:00","PassportIssueCountry":null,"PromoCode":null,"TierCode":null,"OLDFFPNumber":null,"CommunicationDetails":[{"ActionMode":null,"PhoneType":"CEL","CallingCode":"91","CountryCode":"IN","PhoneNumber":"6565656566","IsPhoneNumberChanged":false,"Preferred":"Y","Valid":"Y"}],"TravelCoOrdinators":[{"ActionMode":"I","Title":"MR","FirstName":"Berry","MiddleName":null,"LastName":"Joe","DOB":null,"Gender":null,"Nationality":null,"IDCardNumber":null,"PassportNumber":null,"EmailId":"bbsme001@berryjoe.com","IsEmailIdChanged":false,"TravelCoOrdinatorType":"SMEADMIN","joiningDate":"0001-01-01T00:00:00","PhoneNumber1":null,"PhoneNumber2":null,"MobileCountryCode":"IN","MobileCallingCode":"91","MobileNumber":"878787878874","JobTitle":null,"Department":null,"TVCReferenceKey":"a30fb48a-9a9a-497b-b98b-9bbe8c7e3ab4","InactivatedBy":null,"InactivateDate":"0001-01-01T00:00:00","ReasonForInactivation":null}]} 













select * from Contact_Details cd where cd.contact_type ='PA' order by 1 des

  --- Audit Table
  -- Sequence -- Create sequence 
create sequence INC_AGENT_PORTAL_ACCESS_AUD_SEQ
minvalue 1
maxvalue 9999999999999999999999999999
start with 208972
increment by 1
cache 20;

  
  
  -- Create table
create table INC_AGENT_PORTAL_ACCESS_AUD
(
  AGENT_PORTAL_ACCESS_AUD_ID   NUMBER not null,
  AGENT_PORTAL_ACCESS_ID NUMBER(15) not null,
  TICKETING_AGENT_ID        NUMBER(15) not null,
  CREATED_BY         VARCHAR2(15) not null,
  CREATED_DATE       TIMESTAMP(0) not null,
  LAST_MODIFIED_BY   VARCHAR2(15),
  LAST_MODIFIED_DATE TIMESTAMP(0), 
  CONTACT_DETAIL_ID  NUMBER(15) not null,
  SYNC_STATUS        VARCHAR2(30),
  ACTIVE             VARCHAR2(1),
  TRANSACTION_MODE         VARCHAR2(1) not null,
  AUD_CREATED_BY           VARCHAR2(20),
  AUD_CREATED_DATE         TIMESTAMP(6)
  
);


-- Sequence -- Create sequence 
create sequence INC_AGENT_PORTAL_ACCESS_SEQ
minvalue 1
maxvalue 9999999999999999999999999999
start with 208972
increment by 1
cache 20;

-- Create table
create table INC_AGENT_PORTAL_ACCESS
(
  AGENT_PORTAL_ACCESS_ID NUMBER(15) not null,
  TICKETING_AGENT_ID        NUMBER(15) not null,
  CREATED_BY         VARCHAR2(15) not null,
  CREATED_DATE       TIMESTAMP(0) not null,
  LAST_MODIFIED_BY   VARCHAR2(15),
  LAST_MODIFIED_DATE TIMESTAMP(0), 
  CONTACT_DETAIL_ID  NUMBER(15) not null,
  SYNC_STATUS        VARCHAR2(30),
  ACTIVE             VARCHAR2(1)
);








https://apc01.safelinks.protection.outlook.com/?url=http%3A%2F%2Faemuat.qatarairways.com.qa%2Fcontent%2Fglobal%2Fen%2Fcorporate-travel%2Fjoin-now-verification.html%3Fvid%3D163be43a-660f-4c40-a45d-25572e248145&data=04%7C01%7C%7C4b51d50f162047911ece08d9a8c87244%7C9d95cde8c4ec4b9c8ee2249d44b79acf%7C0%7C0%7C637726401137656161%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=HYbPOmzYpLIDdULiLhryDivL5tksGnr2onpkx1iD1Hg%3D&reserved=0


https://apc01.safelinks.protection.outlook.com/?url=http%3A%2F%2Faemuat.qatarairways.com.qa%2Fcontent%2Fglobal%2Fen%2Fcorporate-travel%2Fjoin-now-verification.html%3Fvid%3D19280b92-b8f1-4999-8efb-09b358346089&data=04%7C01%7C%7C8990928ef8c64114712808d9a801545e%7C9d95cde8c4ec4b9c8ee2249d44b79acf%7C0%7C0%7C637725545940072722%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=U6ZbPJFdoLeAADrNJHwOPSDBJA%2BWODXj%2FmpxyjK7reA%3D&reserved=0


CP from Acc
INQ0004
anusaraamunugama@gmail.com

https://aemuat.qatarairways.com.qa/content/global/en/corporate-travel/reset-password.html?activityCode=SME&token=2K9G91CQ44D9DS16386R828595053H28F52&platform=WEB

https://apc01.safelinks.protection.outlook.com/?url=http%3A%2F%2Faemuat.qatarairways.com.qa%2Fcontent%2Fglobal%2Fen%2Fcorporate-travel%2Fjoin-now-verification.html%3Fvid%3D4cc1344e-4607-42a6-88c4-3d4d38437db3&data=04%7C01%7C%7Ceb5c09b8efb14ab9f69008d9a7389eaf%7C9d95cde8c4ec4b9c8ee2249d44b79acf%7C0%7C0%7C637724683889800511%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C1000&sdata=DYI9CKESOMEp95Xas8C4ThwTkkfthclTik%2F%2BR771mco%3D&reserved=0

https://apc01.safelinks.protection.outlook.com/?url=http%3A%2F%2Faemuat.qatarairways.com.qa%2Fcontent%2Fglobal%2Fen%2Fcorporate-travel%2Fjoin-now-verification.html%3Fvid%3Deb09fb08-dabc-426e-ad31-bf7ea01fe054&data=04%7C01%7C%7C8682b2a0f751436ff4d708d9a734b6c1%7C9d95cde8c4ec4b9c8ee2249d44b79acf%7C0%7C0%7C637724667115524093%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C1000&sdata=wPK%2Fvs%2FbZsGl%2FbQY2Z8agbUqts3QpgmhaGGzw5uK3MA%3D&reserved=0

https://apc01.safelinks.protection.outlook.com/?url=http%3A%2F%2Faemuat.qatarairways.com.qa%2Fcontent%2Fglobal%2Fen%2Fcorporate-travel%2Fjoin-now-verification.html%3Fvid%3D2fcc7d50-4413-4700-9742-5668240bff38&data=04%7C01%7C%7Ceee91f9f584040beae8a08d9a51bfc52%7C9d95cde8c4ec4b9c8ee2249d44b79acf%7C0%7C0%7C637722361907604754%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C1000&sdata=XCuy0%2Bt%2B%2BjwxKtFnZF0X0H5ZWB%2B9V0WtLCno8LTyCxM%3D&reserved=0


https://apc01.safelinks.protection.outlook.com/?url=http%3A%2F%2Faemuat.qatarairways.com.qa%2Fcontent%2Fglobal%2Fen%2Fcorporate-travel%2Fjoin-now-verification.html%3Fvid%3Ddc229089-4927-41c0-be5b-426fcbcd11f8&data=04%7C01%7C%7C73fca171b27644d7f8f608d9a51a654e%7C9d95cde8c4ec4b9c8ee2249d44b79acf%7C0%7C0%7C637722355062280571%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C1000&sdata=hoEAA3Y3DWBQvbspfCBKElp57jjYLm%2B%2BdUT39iHL9Tc%3D&reserved=0


CORPORATE_USER_LINK_SEQ

https://apc01.safelinks.protection.outlook.com/?url=http%3A%2F%2Faemuat.qatarairways.com.qa%2Fcontent%2Fglobal%2Fen%2Fcorporate-travel%2Fjoin-now-verification.html%3Fvid%3Dcb928a37-fc97-4f91-b53a-b27a8f61f2dd&data=04%7C01%7C%7C106d1d440d2c4afab8e708d9a5048d66%7C9d95cde8c4ec4b9c8ee2249d44b79acf%7C0%7C0%7C637722261242202553%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C1000&sdata=vVrgU7ffcIjgIO7Koq7xOiid%2BomGl8ySP3RwLPxOBKo%3D&reserved=0


QLAS_APP_OWNER.CORPORATE_USER_LINK_SEQ

https://apc01.safelinks.protection.outlook.com/?url=http%3A%2F%2Faemuat.qatarairways.com.qa%2Fcontent%2Fglobal%2Fen%2Fcorporate-travel%2Fjoin-now-verification.html%3Fvid%3D390a3346-d737-4c7d-8a22-2cf7249c7b0e&data=04%7C01%7C%7Cd257efd7dcc7428024d608d9a4f40f09%7C9d95cde8c4ec4b9c8ee2249d44b79acf%7C0%7C0%7C637722190423498165%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C1000&sdata=9lNk24%2BD566v6dXzMF%2Bvd3WgtuEHFMh62khsuxrEdUg%3D&reserved=0


https://apc01.safelinks.protection.outlook.com/?url=http%3A%2F%2Faemuat.qatarairways.com.qa%2Fcontent%2Fglobal%2Fen%2Fcorporate-travel%2Fjoin-now-verification.html%3Fvid%3Db3325457-2cf9-4e1e-b41c-aa8499104b8b&data=04%7C01%7C%7Cf82e4af129954783089008d9a4ede385%7C9d95cde8c4ec4b9c8ee2249d44b79acf%7C0%7C0%7C637722163920562541%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C1000&sdata=0WlWxJEujRgT2bWFr1cMP24A7OqSXKlrJ25tzVkbaiE%3D&reserved=0



 https://azuredevops.qatarairways.com.qa/devops/Digital%20Commercial/Galaxy_GlobalSales/_workitems/edit/95755

QLAS_APP_OWNER

/^(?:[a-z0-9A-Z$&'+/_-]+(?:\.[a-z0-9A-Z$&'+/_-]+)*@(?:[a-z0-9A-Z](?:[a-z0-9A-Z-]*[a-z0-9A-Z])?\.)+[a-z0-9A-Z](?:[a-z0-9A-Z-]*[a-z0-9A-Z])?)$/;



2bc7c7b3-ca45-4b75-bab3-0f7c9039e53b



TETS@TESTCOMMERCIAL1.COM

TETS@TESTCOMMERCIAL1.COM

Input ActivateCorporateonForNCP verification code
E_MENRL_PSD_20

PPFGenErrorCodesDictionary.Add("E_MENRL_PSD_20", "Email ID conflicts with another profile in the system, please provide a unique email ID");v

LogVerifyEmailToQueue
 SELECT cond.contact_type, CCM.CONTACT_COMMUNICATION_ID, CCM.COMMUNICATION_VALUE  FROM CONTACT_DETAILS cond  ,contact_communication CCM , Offer_Deal_Codes odc ,account_subscriptions  ACS
                                
                               WHERE cond.contact_detail_id = CCM.CONTACT_DETAIL_ID AND ACS.ACCOUNT_SUBSCRIPTION_ID  = odc.account_subscription_id  
                               AND ODC.DEAL_CODE   = 'INCFV' AND cond.customer_profile_id   =ACS.CUSTOMER_PROFILE_ID
                               AND CCM.COMMUNICATION_TYPE  ='EMAIL';
                               
                               
  UPDATE contact_communication  SET COMMUNICATION_VALUE ='bbberry_accelerate@aol.com'   WHERE CONTACT_COMMUNICATION_ID =29277;
                               
                               




INQ001A

bbberry_accelerate@aol.com

https://apc01.safelinks.protection.outlook.com/?url=http%3A%2F%2Faemuat.qatarairways.com.qa%2Fcontent%2Fglobal%2Fen%2Fcorporate-travel%2Fjoin-now-verification.html%3Fvid%3D3ea32b00-30b4-4fc7-bb23-ad9ad4625c8a&data=04%7C01%7C%7Cf7be10b0d0484e6ad7e208d99dd394e6%7C9d95cde8c4ec4b9c8ee2249d44b79acf%7C0%7C0%7C637714354384425785%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C1000&sdata=pb0HjeztruKTUi2QhR0sa9mZ1aGoGL%2BaCH7W0yLu0ys%3D&reserved=0

CORPORATE_USER_LINK (CORPORATE_USER_LINK_ID  NUMBER NOT NULL,

                                    CORPORATE_PROFILE_ID  NUMBER NOT NULL, 

                                    USER_ID               NUMBER NOT NULL,

                                    ACTIVE                VARCHAR2(1) NOT NULL,

                                    CREATED_BY            VARCHAR2(15) NOT NULL,

                                    CREATED_DATE          DATE NOT NULL,

                                    LAST_MODIFIED_BY      VARCHAR2(15), 

                                    LAST_MODIFIED_DATE    DATE);

CREATE SEQUENCE CORPORATE_USER_LINK_SEQ;

 

 

CREATE TABLE CORPORATE_USER_LOGIN_AUDIT(CORP_USER_LOGIN_AUDIT_ID NUMBER NOT NULL,

                                        USER_ID         NUMBER NOT NULL,

                                        CORPORATE_PROFILE_ID NUMBER NOT NULL,

                                        LOGIN_DATE      DATE NOT NULL,

                                        CREATED_BY            VARCHAR2(15) NOT NULL,

                                        CREATED_DATE          DATE NOT NULL,

                                        LAST_MODIFIED_BY      VARCHAR2(15), 

                                        LAST_MODIFIED_DATE    DATE);

CREATE SEQUENCE CORP_USER_LOGIN_AUDIT_SEQ;





ZAQ001Q


rahiman@salaminternational.com

lead-utils.service.ts

0b51df62
Removal of service FetchAmendmentTypes

AH20253808@wipro.com

AHMED SHAVALI

0b51df62
Removal of service FetchAmendmentTypes

\\A(?:[a-z0-9A-Z$&'+/_-]+(?:\\.[a-z0-9A-Z$&'+/_-]+)*@(?:[a-z0-9A-Z](?:[a-z0-9A-Z-]*[a-z0-9A-Z])?\\.)+[a-z0-9A-Z](?:[a-z0-9A-Z-]*[a-z0-9A-Z])?)\\Z



\\A(?:[a-z0-9A-Z$&'+/_-]+(?:\\.[a-z0-9A-Z$&'+/_-]+)*@(?:[a-z0-9A-Z](?:[a-z0-9A-Z-]*[a-z0-9A-Z])?\\.)+[a-z0-9A-Z](?:[a-z0-9A-Z-]*[a-z0-9A-Z])?)\\Z

("\\A(?:[a-z0-9A-Z$&'+/_-]+(?:\\.[a-z0-9A-Z$&'+/_-]+)*@(?:[a-z0-9A-Z](?:[a-z0-9A-Z-]*[a-z0-9A-Z])?\\.)+[a-z0-9A-Z](?:[a-z0-9A-Z-]*[a-z0-9A-Z])?)\\Z")

/^(?:[a-z0-9A-Z$&'+/_-]+(?:\.[a-z0-9A-Z$&'+/_-]+)*@(?:[a-z0-9A-Z](?:[a-z0-9A-Z-]*[a-z0-9A-Z])?\.)+[a-z0-9A-Z](?:[a-z0-9A-Z-]*[a-z0-9A-Z])?)$/;

rahiman@salaminternational.com

a.rahiman@salaminternational.com


[1:55 PM] 
info@tblfragrances.com 




https://apc01.safelinks.protection.outlook.com/?url=http%3A%2F%2Faemuat.qatarairways.com.qa%2Fcontent%2Fglobal%2Fen%2Fcorporate-travel%2Fjoin-now-verification.html%3Fvid%3D96dbb6d0-e262-44b5-a623-e7450740ccdb&data=04%7C01%7C%7C389961f465c54d5e24e708d996aa2d11%7C9d95cde8c4ec4b9c8ee2249d44b79acf%7C0%7C0%7C637706479919082381%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C1000&sdata=MAZEVofp9zB8sMPl8IWAZuxF3RoYnPDYMl08xpW5waU%3D&reserved=0




95755 : Beyond Business - Option to export Incentive report in Galaxy 2.0

110841 System not sending the user name and password details to customer after Qmice lead qualified.
74184 Beyond Business_Recurring Issue 




a6336808-cc69-4dcc-ae6a-3952d176521a



a6336808-cc69-4dcc-ae6a-3952d176521a
74184 Beyond Business_Recurring Issue 



SWDOHD2PGLX0001


 INPROGRESS
 --  Update Description
 UPDATE BB_AMENDMENT_REQUEST SET  DESCRIPTION =REPLACE(DESCRIPTION, '6000', '3000')  WHERE amendment_id IN 
 (SELECT bb_promo_amd_id FROM BB_PROMO  WHERE promo_code='BBEN0681');
 
 -- Update Value
 UPDATE  BB_PROMO SET qrewards_value = '3000' WHERE promo_code='BBEN0681';
 
 


P - Total Qrewards Earned
Q - Total Qrewards Redeemed
R - Total Qrewards Balance
S - Qrewards to Expiry
T - Expiry Date

U - Company Principal Name
V - Company Principal Email
W - Program Admin Name
X - Program Admin Email
Y - Total Eligible Qrevenue
Z - Total Non-Eligible Qrevenue
AA - Total Qrevenue
Sales Executive Level-3 --> 24960 - Adriana Mathaus

 

Sales Manager Level-2 --> 46841 - Bijoy Padmanabhan

 

Sales Products & Development -> 63802 - Ala

 

Country Manager --> 33682 - Hendry Moses      And Country Manager -> 50728 - Lisa

 

Country Admin --> T14211 (Bernard Joseph)

 

Regional SVP --> 24538 - Gunter Saurwein

 

Head of Pricing --> 91365 - Karthik Viswanathan

 

Manager Corporate Channel Development --> 58481 - Daniel Jung

 

Tariff --> 35741 - Binoy Mathew

 

HO Channel Owner --> 37601

 

GLS Mice User -> Winnoo Walson - 29675

54220  JON


NCP Elevate:



User Name : berry_elevate@outlook.com

Password : Qatar@12

NCP Accelerate:



User Name : berry_accelerate@outlook.com

Password : Qatar@123

NCP Ascent:


INCBG  working
User Name : ascenttest01@outlook.com

Password : Qatar@123

NCP Advance:



User Name : berry_advance@outlook.com

Password : Qatar@123


NCP Achieve:



User Name : berry_achieve@outlook.com

Password : Qatar@123
