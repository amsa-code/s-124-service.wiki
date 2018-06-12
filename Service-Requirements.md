# Navigational Warnings Service Requirements

Under the umbrella of the Maritime Connectivity Platform countries in the Asia Pan-Pacific region would like to publish Navigation Warnings for access by secure (and possibly authenticated) web-services. This page is for gathering requirements for such a service. 

To establish **functional requirements** (what the system should do)  we will need coverage of these issues: 

* [What is a Navigational Warning (NW)?](#what-is-a-navigational-warning) 
* [Who currently receives NWs and for what purpose?](#who-currently-receives-nws-and-for-what-purpose) (vessels) 
* [Who else wants to receive NWs and for what purpose?](#who-else-wants-to-receive-nws-and-for-what-purpose) (e.g relatives/friends of mariners, maritime companies, journalists, meteorological orgs, state, port and local authorities, rescue coordination centres, defence) 
* [What is the current format of a NW (Plain Text)?](what-is-the-current-format-of-a-nw-plain-text) (is there a specification?) 
* [What is the proposed new format of a NW (S-124 XML)?](#what-is-the-new-s-124-xml-format-for-nws) 
* [How mature is the new S-124 XML format?](#are-there-problems-with-the-s-124-xml-schema) (are there any blockers and where is the specification?) 
* [What is the data model of a NW?](#s-124-data-model) (should be visible in the XML schema which is where?) 
* [How big is an NW message (old and new format)?](#how-often-are-nws-published-and-how-big-are-they) (e.g. min, max, avg size) 
* [How many NWs are concurrently valid and what growth do we expect in the future?](#how-many-concurrently-valid-nws-do-we-expect) (domestic vessels?) 
* What limitations are there with the new NW format? (e.g. GML support in browser, mobile platform support, language platform support) 
* [What is the lifecycle of a Navigational Warning?](#what-is-the-lifecycle-of-a-navigational-warning) (are they immutable or will updates occur to the S-124 XML file without status change?) 
* [What are the advantages of using the S-124 format via a web service?](#what-are-the-advantages-of-using-the-s-124-format-via-a-web-service)
* How often do the different categories of user require updates? 
* What are the short-term use cases for the NWs (South Korean managed Browser client)? 
* What are the long-term use cases for the NWs? (Vessel nav system integration) 
* What access patterns to the service will be required? (to be discussed in use cases, e.g. filtered search vs simple lookup) 
* What are the current communication constraints in the region (bandwidth, cost/MB)? 
* What will communication be like in the short and long-term? 
* Do users need to be authenticated? 
* What internationalisation support is required? (S-124 XML format has some support already) 
* [What are our auditing requirements?](#what-are-our-auditing-requirements) 
* What can we learn from Korea's SMART Navigation initiatives? (what NW schema do they use?) 
* [What can we learn from the Baltic Navigational Warning Service (BNWS)?](#what-can-we-learn-from-the-baltic-navigational-warning-system-bnws)

To establish **non-functional requirements** (how the system should be)  we will need coverage of these issues: 

* Secure protocols should be used exclusively (e.g. HTTPS)
* Open standard formats and protocols should be used (e.g. GML is an OGC Standard) 
* Multiple response format support? (e.g. XML and JSON, GML, GeoJSON) 
* High consensus conventions should be followed in API (e.g path naming) 
* Availability 
* Latency 
* Scalability 
* Redundancy (e.g. multi-region cloud deployment) 
* Platform updates 
* Versioning (path based?) 
* Maintainability 
* Operating cost for service 
* Cost to implement service 
* Security 
* Content checking for malware/virus 
* Denial-of-service (DOS) attacks (both intentional and unintentional) 

## What is a Navigational Warning? 

Navigational Warnings are issued regularly by authorities and contain information that pose an immediate hazard to navigation.  In the region X below for instance, NWs are broadcast by the Australian RCC via Inmarsat-C as Enhanced Group Calls (EGC).  

**Figure 1:** TODO what do the areas below signify (e.g. in terms of responsibility). 

![image1](https://raw.githubusercontent.com/amsa-code/s-124-service/master/docs/images/image1.png)

## Who currently receives NWs and for what purpose? 

Vessels (generally large?) , Defence, media (?), SAR, Port Authorities? 

Vessels want to know for their safety or to assist with an incident (?). The may be quite distant from the region of interest but planning to travel to that region. 

Defence wants to know for the safety of vessel and aircraft assets and for situational awareness. 

Search and Rescue bodies want to know to confirm that their broadcasts went out. 

Port Authorities? 

Others? 

## Who else wants to receive NWs and for what purpose?  

(e.g relatives/friends of mariners, maritime companies, journalists, meteorological orgs, port authorities, rescue coordination centres, defence) 

## What is the current format of a NW (Plain Text)? 

Here's an example: 

Initial Message 

**Timestamp:**  12/APR/18 14:54:21 <br/>
**Subject:** AUSCOAST 081/18 <br/>
**Body:** <br/>

```
P 121453Z APR 18 
FM JRCC AUSTRALIA 
TO AUSTRALIAN BORDER FORCE (AMBOC) 
HYDRO RAN 
HQJOC MAROPS 
CTG 627.0 
HQJOC 
AMS (NAVIGATION AIDS MAINTENANCE) 
NS OUTAGE 
COAST RADIO DARWIN 
COAST RADIO PERTH / PORT HEDLAND 
WILUNA RADIO NT 
IOR 
POR 
  
BT 
UNCLAS 
SIC LTJ 
SUBJ: AUSCOAST WARNING 
1.  /BEGINTEXT 
SECURITE 
FM RCC AUSTRALIA 121453Z APR 18  
AUSCOAST WARNING 081/18 
PORT HEDLAND C2 PILE LIGHT K 1676.2 IN POSITION 19-59.62S 118-26.44E 
UNLIT 
NNNN 
/ENDTEXT 
```
Cancellation: 

**Timestamp:** 16/APR/18 07:27:51 <br/>
**Subject:** CAN AUSCOAST 081/18 <br/>
**Body:** <br/>

```
R 160727Z APR 18 
TO AUSTRALIAN BORDER FORCE (AMBOC) 
AMS (NAVIGATION AIDS MAINTENANCE) 
HQJOC 
COAST RADIO DARWIN 
COAST RADIO PERTH / PORT HEDLAND 
HYDRO RAN 
HQJOC MAROPS 
NS OUTAGE 
IOR 
POR 
CTG 627.0 
WILUNA RADIO NT 
  
BT 
UNCLAS 
SIC LTJ 
SUBJ: AUSCOAST WARNING CANCELLATION 081/18 
A.  JRCC AUSTRALIA 121456 UTC APR 2018 
1.  /BEGINTEXT 
SECURITE 
FM JRCC AUSTRALIA 160727Z APR 18 
CANCEL AUSCOAST WARNING 081/18 
PORT HEDLAND C2 PILE LIGHT IN POSITION 19 59.62 S 118 26.44 E 
RESTORED TO NORMAL 
NNNN 
/ENDTEXT 
2. COAST RADIO STATIONS PSE BCAST CANCELLATION ONCE ONLY NEXT SKED 
```
## How often are NWs published and how big are they? 

In the 90 days to 16 May 2018 360 NW EGC broadcasts were published by the Australian RCC. The average message size was 742 bytes, min size was 25 bytes, max size was 2156 bytes. 

**Figure 2:** Distribution of Australian message sizes in bytes in plain text format over 90 days to 16 May 2018 

![image2](https://raw.githubusercontent.com/amsa-code/s-124-service/master/docs/images/image2.png)

## How many concurrently valid NWs do we expect?
A sample from early April 2018 for the Australian region showed that 26 warnings were current that day.

TODO What is the range for European waters? Asian waters?

## What is the new S-124 XML format for NWs? 

The S-124 Correspondence Group within IHO is tasked with developing a specification for NWs. 

The objective is to develop an S-100 product specification for Navigational Warnings (MSI/NWs) to improve dissemination and integration within bridge systems and shore systems via a digital format. The product specification is expected to contribute to the technical infrastructure of the e-navigation as designed by IMO and to the modernization of the Global Maritime Distress and Safety Systems (GMDSS).  

Documents for the correspondence group including the s-124 schema are [here](https://www.iho.int/srv1/index.php?option=com_content&view=article&id=611&Itemid=850&lang=en).

### Example of S-124 XML format 
Generated from a NIORD unit test: 
 
```xml
<?xml version="1.0" encoding="UTF-8"?> 
<S124:DataSet xmlns:S124="http://www.iho.int/S124/gml/1.0" 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xmlns:gml="http://www.opengis.net/gml/3.2" 
    xmlns:S100="http://www.iho.int/s100gml/1.0" 
    xmlns:xlink="http://www.w3.org/1999/xlink" 
    xsi:schemaLocation="http://www.iho.int/S124/gml/1.0 S124.xsd" 
    gml:id="DK.NW-014-17"> 
    <gml:boundedBy> 
        <gml:Envelope srsName="EPSG:4326"> 
            <gml:lowerCorner>56.7 10.268</gml:lowerCorner> 
            <gml:upperCorner>56.7 10.268</gml:upperCorner> 
        </gml:Envelope> 
    </gml:boundedBy> 
    <imember> 
        <S124:S124_NWPreamble 
            gml:id="PR.DK.NW-014-17"> 
            <id>urn:mrn:iho:nw:dk:nw-014-17</id> 
            <messageSeriesIdentifier> 
                <NameOfSeries>Danish Nav Warn</NameOfSeries> 
                <typeOfWarning>coastal</typeOfWarning> 
                <warningNumber>14</warningNumber> 
                <year>17</year> 
                <productionAgency> 
                    <language>eng</language> 
                    <text>DANISH MARITIME AUTHORITY</text> 
                </productionAgency> 
                <country>DK</country> 
            </messageSeriesIdentifier> 
            <sourceDate>2017-05-10</sourceDate> 
            <generalCategory>aids to navigation</generalCategory> 
            <generalArea>Kattegat</generalArea> 
            <locality> 
                <language>eng</language> 
                <text>Randers Fiord</text> 
            </locality> 
            <title> 
                <language>eng</language> 
                <text>Denmark. Kattegat. Randers Fiord. Light buoy 
                    replaced.</text> 
            </title> 
            <theWarningPart xlink:href="#DK.NW-014-17.1" /> 
        </S124:S124_NWPreamble> 
    </imember> 
    <member> 
        <S124:S124_NavigationalWarningPart 
            gml:id="DK.NW-014-17.1"> 
            <id>urn:mrn:iho:nw:dk:nw-014-17.1</id> 
            <geometry> 
                <S100:pointProperty> 
                    <S100:Point gml:id="G.DK.NW-014-17.1" 
                        srsName="EPSG:4326"> 
                        <gml:pos> 56.7 10.268 
                        </gml:pos> 
                    </S100:Point> 
                </S100:pointProperty> 
            </geometry> 
            <Subject> 
                <language>eng</language> 
                <text>The south cardinal light buoy in pos. 56° 42.0'N - 
                    010° 16.1'E has been replaced with a green buoy. 
                </text> 
            </Subject> 
            <fixedDateRange> 
                <timeOfDayStart>09:47:22Z</timeOfDayStart> 
                <dateStart> 
                    <date>2017-05-10</date> 
                </dateStart> 
            </fixedDateRange> 
            <header xlink:href="#PR.DK.NW-014-17" /> 
        </S124:S124_NavigationalWarningPart> 
    </member> 
</S124:DataSet> 
```
 
## S-124 Data Model 

[S124.xsd](https://github.com/amsa-code/s-124-service/tree/master/src/main/xsd/S124.xsd)(copied from S-124 CG documents).

Based on the schema, part of the data model for the message above is pictured: 
 
**Figure 3:** S124_NWPreamble 
 
![image3](https://raw.githubusercontent.com/amsa-code/s-124-service/master/docs/images/image3.png)

**Figure 4:** S124_NavigationalWarningPart 

![image4](https://raw.githubusercontent.com/amsa-code/s-124-service/master/docs/images/image4.png)

## Are there problems with the S-124 XML schema? 

Based on the Niord schema linked above. 

* <strike>The enumerations *generalAreaType*, *countryType* only have European values</strike>
* <strike>With fixed enumerations how will we accommodate country changes (new countries do appear now and then!). New versions of the schema means software updates so perhaps better to make the schema more flexible now.</strike>
* The *Type* suffix on complex and simple types is unnecessary. Moreover it adds clutter, worsens readability and has an identical effect on code generated from the schema. There is no namespace ambiguity between xsd elements and types! 
* <strike>The *fixedDateRange* element looks a bit odd but on inspection of the schema looks to allow for separate specification of a time range within a date range (e.g. daylight hours only for a week, was this really the intent?). TODO Send comment to S-124 CG to ask that the modelling intent be documented in the xsd so that the model itself can be assessed.</strike>
* Why does `S124.xsd` have top-level elements other than *DataSet*? 
* <strike>Nit: *Subject* should be lower case for consistency</strike>
* <strike>Nit: *NameOfSeries* should be *nameOfSeries* for consistency</strike>

## What limitations are there with the S-124 XML format? 

Browser support (OpenLayers supports GML, others?) 

## What is the lifecycle of a Navigational Warning? 

### Current lifecycle 
The lifecycle of a Navigational Warning (Plain Text) is (in EBNF):  

```
NW ::= PUBLISHED  REPEAT* (CANCELLED REPEAT*)? 
```

That is a message is published (broadcast via Inmarsat-C) and repeatedly broadcast 0 to many times then optionally cancelled (an explicit cancellation message is broadcast). Not all messages are explicitly cancelled, many just stop being broadcast. 

So if any change is made to the warning the warning is cancelled and a new one published.  

### S-124 via web API lifecycle 

The lifecycle of a Navigational Warning (S-124 via web api) will be slightly different: 

```
NW ::= PUBLISHED UPDATED* CANCELLED? 
```

Are there any use cases where we would update the S-124 XML (for example a tweak to the GML region) or fix invalid or non-compliant xml but not change the Inmarsat-C broadcast NW? Dave Moten assumes yes! (??). 

We should bear in mind that an authoring system for S-124 warning should not have to support the update action (cancellation and republish is always an option). However, the S-124 lifecyle is connected to the Plain Text Inmarsat-c message lifecycle so it may not be desirable to cancel and republish a current NW Plain Text warning where no change in its content occurs (because of a change in GML only for instance)! 

## What are the advantages of using the S-124 format via a web service?

TODO

## What are our auditing requirements? 

Ensure that retrieved S-124 message content is immutable. So that if a client accesses a particular url a year ago that url still returns the same content (barring system redesign of course). TODO express this as a requirement. Storage requirements would be pretty small (<1MB a day). 

Access logging? 

## What can we learn from the Baltic Navigational Warning System (BNWS)?

The BNWS takes an interesting approach in that ships are expected to submit a Voyage Plan and according to that (and their detected position) focused Navigational Warning updates are delivered to the ship (polled pull?).

The purpose of BNWS is (from *Baltic Navigational Warning Service instance description_0.11.docx*):

>to provide the service consumer, i.e. ship, with only those warnings that are relevant for that specific route that they intend to sail/are currently at and at the time specified in the route schedule. Moreover, the warnings will be displayed directly in ECDIS and automatically deleted when they are expired and no longer valid.

Its stated benefits are:

* Reduced workload – No need to manually plot positions/areas received by NAVTEX/voice communication at ENC/paper chart. This allows the navigator to concentrate on safely navigating the ship
* Increased safety of navigation – According to London P&I Club Insurance inspections regularly find deficiencies in managing navigation warnings and notices to mariners as officers fail to implement navigational safety notices. By providing the notices directly to ships ECDIS manual work and risk of missing important information is reduced and T&P notices can be received digitally already before sent out as ENC updates. In addition all Temporary and Provisional (T&P) Notice to Mariners are not sent out today which means that full ECDIS ships, sailing paperless, do not get all notices. 
* Reduced human errors – As warnings are provided digitally and seamlessly shown directly on ECDIS possible human errors possible errors in misunderstandings and manual plotting can be avoided.
* Increased Navigational Warning focus - Since only notices relevant for the planned and/ or actual route will be sent to the ECDIS, the Officer On Watch can concentrate on these and need not bother with warnings issued outside the adjacent areas.


