This page lists Task resources that can be used to start the ping process variants. To send the corresponding Task resources to the DSF FHIR server, the following cURL command could be used:

```shell
curl -H "Accept: application/fhir+xml" -H "Content-Type: application/fhir+xml" \
-d @task.xml \
--ssl-no-revoke --cacert ca-certificate.pem \
--cert client-certificate.pem \
--key client-certificate_private-key.pem \
https://<dsf-fhir-base-url>/fhir/Task
```

*Notice: On Windows you need to remove the `\` multi-line command seperators.*

The individual parts of the command have the following meaning:

* `task.xml` contains the corresponding Task resource from below
* `ca-certificate.pem` contains the CA certificate chain issuing your client-certificate
* `client-certificate.pem` contains your client-certificate
* `client-certificate_private-key.pem` contains the private-key belonging to your client-certificate
* `<dsf-fhir-base-url>` needs to be replaced with the base url of your DSF FHIR server


## Start Ping Process

```xml
<Task xmlns="http://hl7.org/fhir">
   <meta>
      <profile value="http://highmed.org/fhir/StructureDefinition/task-start-ping|0.6.0" />
   </meta>
   <instantiatesUri value="http://highmed.org/bpe/Process/ping/0.6.0" />
   <status value="requested" />
   <intent value="order" />
   <!-- Example: <authoredOn value="2022-05-01T15:00:00+02:00" /> -->
   <authoredOn value="<REPLACE-WITH-DATE-TIME>" />
   <requester>
      <type value="Organization" />
      <identifier>
         <system value="http://highmed.org/sid/organization-identifier" />
         <!-- Example: <value value="ukhd.de" /> -->
         <value value="<REPLACE-WITH-YOUR-ORGANIZATION-IDENTIFIER>" />
      </identifier>
   </requester>
   <restriction>
      <recipient>
         <type value="Organization" />
         <identifier>
            <system value="http://highmed.org/sid/organization-identifier" />
            <!-- Example: <value value="ukhd.de" /> -->
            <value value="<REPLACE-WITH-YOUR-ORGANIZATION-IDENTIFIER>" />
         </identifier>
      </recipient>
   </restriction>
   <input>
      <type>
         <coding>
            <system value="http://highmed.org/fhir/CodeSystem/bpmn-message" />
            <code value="message-name" />
         </coding>
      </type>
      <valueString value="startPing" />
   </input>
</Task>
```


## Start Autostart Process

```xml
<Task xmlns="http://hl7.org/fhir">
   <meta>
      <profile value="http://highmed.org/fhir/StructureDefinition/task-start-ping-autostart|0.6.0" />
   </meta>
   <instantiatesUri value="http://highmed.org/bpe/Process/pingAutostart/0.6.0" />
   <status value="requested" />
   <intent value="order" />
   <!-- Example: <authoredOn value="2022-05-01T15:00:00+02:00" /> -->
   <authoredOn value="<REPLACE-WITH-DATE-TIME>" />
   <requester>
      <type value="Organization" />
      <identifier>
         <system value="http://highmed.org/sid/organization-identifier" />
         <!-- Example: <value value="ukhd.de" /> -->
         <value value="<REPLACE-WITH-YOUR-ORGANIZATION-IDENTIFIER>" />
      </identifier>
   </requester>
   <restriction>
      <recipient>
         <type value="Organization" />
         <identifier>
            <system value="http://highmed.org/sid/organization-identifier" />
            <!-- Example: <value value="ukhd.de" /> -->
            <value value="<REPLACE-WITH-YOUR-ORGANIZATION-IDENTIFIER>" />
         </identifier>
      </recipient>
   </restriction>
   <input>
      <type>
         <coding>
            <system value="http://highmed.org/fhir/CodeSystem/bpmn-message" />
            <code value="message-name" />
         </coding>
      </type>
      <valueString value="startPingAutostart" />
   </input>
   <input>
      <type>
         <coding>
            <system value="http://highmed.org/fhir/CodeSystem/bpmn-message" />
            <code value="business-key" />
         </coding>
      </type>
      <!-- Example: <valueString value="e3567a32-1c59-43c6-b0b5-977caf926a1b" /> -->
      <valueString value="<REPLACE-WITH-UUID>" />
   </input>
</Task>
```


## Stop Autostart Process

```xml
<Task xmlns="http://hl7.org/fhir">
   <meta>
      <profile value="http://highmed.org/fhir/StructureDefinition/task-stop-ping-autostart|0.6.0" />
   </meta>
   <instantiatesUri value="http://highmed.org/bpe/Process/pingAutostart/0.6.0" />
   <status value="requested" />
   <intent value="order" />
   <!-- Example: <authoredOn value="2022-05-01T15:00:00+02:00" /> -->
   <authoredOn value="<REPLACE-WITH-DATE-TIME>" />
   <requester>
      <type value="Organization" />
      <identifier>
         <system value="http://highmed.org/sid/organization-identifier" />
         <!-- Example: <value value="ukhd.de" /> -->
         <value value="<REPLACE-WITH-YOUR-ORGANIZATION-IDENTIFIER>" />
      </identifier>
   </requester>
   <restriction>
      <recipient>
         <type value="Organization" />
         <identifier>
            <system value="http://highmed.org/sid/organization-identifier" />
            <!-- Example: <value value="ukhd.de" /> -->
            <value value="<REPLACE-WITH-YOUR-ORGANIZATION-IDENTIFIER>" />
         </identifier>
      </recipient>
   </restriction>
   <input>
      <type>
         <coding>
            <system value="http://highmed.org/fhir/CodeSystem/bpmn-message" />
            <code value="message-name" />
         </coding>
      </type>
      <valueString value="stopPingAutostart" />
   </input>
   <input>
      <type>
         <coding>
            <system value="http://highmed.org/fhir/CodeSystem/bpmn-message" />
            <code value="business-key" />
         </coding>
      </type>
      <!-- Example: <valueString value="e3567a32-1c59-43c6-b0b5-977caf926a1b" /> -->
      <valueString value="<REPLACE-WITH-BUSINESS-KEY-FROM-START-AUTOSTART>" />
   </input>
</Task>
```