This page lists Task resources that can be used to start the ping processes variants. The following placeholders need to be replaced:

* `<REPLACE-WITH-DATE-TIME>`. e.g., `2022-05-01T15:00:00+02:00`
* `<REPLACE-WITH-YOUR-ORGANIZATION-IDENTIFIER>`, e.g., `ukhd.de`
* `<REPLACE-WITH-UUID>`, e.g., `95decd83-eb93-410b-b0df-6046256edd7d`
* `<REPLACE-WITH-BUSINESS-KEY-FROM-START-AUTOSTART>`, e.g., `95decd83-eb93-410b-b0df-6046256edd7d`

To send the Task resource to the DSF FHIR server, the following cURL command could be used. where

* `task.xml` contains the Task resource from below
* `ca-certificate.pem` contains the CA certificates from issuing the client-certificate
* `client-certificate.pem` contains your client-certificate
* `client-certificate_private-key.pem` contains the client-certificate private-key 
* `<dsf-fhir-base-url>` needs to be replaced with the base url of your DSF FHIR server

```
curl -H "Accept: application/xml+fhir" -H "Content-Type: application/fhir+xml" \
-d @task.xml \
--ssl-no-revoke --cacert ca-certificate.pem \
--cert client-certificate.pem \
--key client-certificate_private-key.pem \
https://<dsf-fhir-base-url>/fhir/Task
```

## Start Ping Process
```xml
<Task xmlns="http://hl7.org/fhir">
   <meta>
      <profile value="http://highmed.org/fhir/StructureDefinition/task-start-ping|0.6.0"></profile>
   </meta>
   <instantiatesUri value="http://highmed.org/bpe/Process/ping/0.6.0"></instantiatesUri>
   <status value="requested"></status>
   <intent value="order"></intent>
   <authoredOn value="<REPLACE-WITH-DATE-TIME>"></authoredOn>
   <requester>
      <type value="Organization"></type>
      <identifier>
         <system value="http://highmed.org/sid/organization-identifier"></system>
         <value value="<REPLACE-WITH-YOUR-ORGANIZATION-IDENTIFIER>"></value>
      </identifier>
   </requester>
   <restriction>
      <recipient>
         <type value="Organization"></type>
         <identifier>
            <system value="http://highmed.org/sid/organization-identifier"></system>
            <value value="<REPLACE-WITH-YOUR-ORGANIZATION-IDENTIFIER>"></value>
         </identifier>
      </recipient>
   </restriction>
   <input>
      <type>
         <coding>
            <system value="http://highmed.org/fhir/CodeSystem/bpmn-message"></system>
            <code value="message-name"></code>
         </coding>
      </type>
      <valueString value="startPing"></valueString>
   </input>
</Task>
```

## Start Autostart Process

```xml
<Task xmlns="http://hl7.org/fhir">
   <meta>
      <profile value="http://highmed.org/fhir/StructureDefinition/task-start-ping-autostart|0.6.0"></profile>
   </meta>
   <instantiatesUri value="http://highmed.org/bpe/Process/pingAutostart/0.6.0"></instantiatesUri>
   <status value="requested"></status>
   <intent value="order"></intent>
   <authoredOn value="<REPLACE-WITH-DATE-TIME>"></authoredOn>
   <requester>
      <type value="Organization"></type>
      <identifier>
         <system value="http://highmed.org/sid/organization-identifier"></system>
         <value value="<REPLACE-WITH-YOUR-ORGANIZATION-IDENTIFIER>"></value>
      </identifier>
   </requester>
   <restriction>
      <recipient>
         <type value="Organization"></type>
         <identifier>
            <system value="http://highmed.org/sid/organization-identifier"></system>
            <value value="<REPLACE-WITH-YOUR-ORGANIZATION-IDENTIFIER>"></value>
         </identifier>
      </recipient>
   </restriction>
   <input>
      <type>
         <coding>
            <system value="http://highmed.org/fhir/CodeSystem/bpmn-message"></system>
            <code value="message-name"></code>
         </coding>
      </type>
      <valueString value="startPingAutostart"></valueString>
   </input>
   <input>
      <type>
         <coding>
            <system value="http://highmed.org/fhir/CodeSystem/bpmn-message"></system>
            <code value="business-key"></code>
         </coding>
      </type>
      <valueString value="<REPLACE-WITH-UUID>"></valueString>
   </input>
</Task>
```

## Stop Autostart Process

```xml
<Task xmlns="http://hl7.org/fhir">
   <meta>
      <profile value="http://highmed.org/fhir/StructureDefinition/task-stop-ping-autostart|0.6.0"></profile>
   </meta>
   <instantiatesUri value="http://highmed.org/bpe/Process/pingAutostart/0.6.0"></instantiatesUri>
   <status value="requested"></status>
   <intent value="order"></intent>
   <authoredOn value="<REPLACE-WITH-DATE-TIME>"></authoredOn>
   <requester>
      <type value="Organization"></type>
      <identifier>
         <system value="http://highmed.org/sid/organization-identifier"></system>
         <value value="<REPLACE-WITH-YOUR-ORGANIZATION-IDENTIFIER>"></value>
      </identifier>
   </requester>
   <restriction>
      <recipient>
         <type value="Organization"></type>
         <identifier>
            <system value="http://highmed.org/sid/organization-identifier"></system>
            <value value="<REPLACE-WITH-YOUR-ORGANIZATION-IDENTIFIER>"></value>
         </identifier>
      </recipient>
   </restriction>
   <input>
      <type>
         <coding>
            <system value="http://highmed.org/fhir/CodeSystem/bpmn-message"></system>
            <code value="message-name"></code>
         </coding>
      </type>
      <valueString value="stopPingAutostart"></valueString>
   </input>
   <input>
      <type>
         <coding>
            <system value="http://highmed.org/fhir/CodeSystem/bpmn-message"></system>
            <code value="business-key"></code>
         </coding>
      </type>
      <valueString value="<REPLACE-WITH-BUSINESS-KEY-FROM-START-AUTOSTART>"></valueString>
   </input>
</Task>
```