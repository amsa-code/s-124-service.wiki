# Navigational Warnings Service Requirements

Under the umbrella of the Maritime Connectivity Platform countries in the Asia Pan-Pacific region would like to publish Navigation Warnings for access by secure (and possibly authenticated) web-services. This page is for gathering requirements for such a service. 

To establish functional requirements (what the system should do)  we will need coverage of these issues: 

* What is a Navigational Warning (NW)? 
* Who currently receives NWs and for what purpose? (vessels) 
* Who else wants to receive NWs and for what purpose? (e.g relatives/friends of mariners, maritime companies, journalists, meteorological orgs, state, port and local authorities, rescue coordination centres, defence) 
* What is the current format of a NW (Plain Text)? (is there a specification?) 
* What is the proposed new format of a NW (S-124 XML) ? 
* How mature is the new S-124 XML format? (are there any blockers and where is the specification?) 
* What is the data model of a NW? (should be visible in the XML schema which is where?) 
* How big is an NW message (old and new format)? (e.g. min, max, avg size) 
* How many NWs are concurrently valid and what growth do we expect in the future? (domestic vessels?) 
* What limitations are there with the new NW format? (e.g. GML support in browser, mobile platform support, language platform support) 
* What is the lifecycle of a Navigational Warning? (are they immutable or will updates occur to the S-124 XML file without status change?) 
* How often do the different categories of user require updates? 
* What are the short-term use cases for the NWs (South Korean managed Browser client)? 
* What are the long-term use cases for the NWs? (Vessel nav system integration) 
* What access patterns to the service will be required? (to be discussed in use cases, e.g. filtered search vs simple lookup) 
* What are the current communication constraints in the region (bandwidth, cost/MB)? 
* What will communication be like in the short and long-term? 
* Do users need to be authenticated? 
* What internationalisation support is required? (S-124 XML format has some support already) 
* What are our auditing requirements? 
* What can we learn from Korea's SMART Navigation initiatives? (what NW schema do they use?) 

To establish non-functional requirements (how the system should be)  we will need coverage of these issues: 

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

Figure 1: TODO what do the areas below signify (e.g. in terms of responsibility). 

![image1](https://raw.githubusercontent.com/amsa-code/s-124-service/master/docs/images/image1.png)

Who currently receives NWs and for what purpose? 

Vessels (generally large?) , Defence, media (?), SAR, Port Authorities? 

 

Vessels want to know for their safety or to assist with an incident (?). The may be quite distant from the region of interest but planning to travel to that region. 

 

Defence wants to know for the safety of vessel and aircraft assets and for situational awareness. 

 

Search and Rescue bodies want to know to confirm that their broadcasts went out. 

 

Port Authorities? 

 

Others? 

 

Who else wants to receive NWs and for what purpose?  

(e.g relatives/friends of mariners, maritime companies, journalists, meteorological orgs, port authorities, rescue coordination centres, defence) 

 

 

What is the current format of a NW (Plain Text)? 

 

Here's an example: 

 

Initial Message 

Timestamp:  12/APR/18 14:54:21 

Subject: AUSCOAST 081/18 

Body: 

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

 

 

Cancellation: 

Timestamp: 16/APR/18 07:27:51 

Subject: CAN AUSCOAST 081/18 

Body: 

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

 

 

How often are NWs published and how big are they? 

 

In the 90 days to 16 May 2018 360 NW EGC broadcasts were published by the Australian RCC. The average message size was 742 bytes, min size was 25 bytes, max size was 2156 bytes. 

 

Figure 2: Distribution of Australian message sizes in bytes in plain text format over 90 days to 16 May 2018 

 

200 
150 
100 
50 
250 
soo 750 1000 1250 1500 1750 2000 2250 
Histogram (Frequency Diagram) 
 

 

What is the new S-124 XML format for NWs? 

 

The S-124 Correspondence Group within IHO is tasked with developing a specification for NWs. 

 

The objective is to develop an S-100 product specification for Navigational Warnings (MSI/NWs) to improve dissemination and integration within bridge systems and shore systems via a digital format. The product specification is expected to contribute to the technical infrastructure of the e-navigation as designed by IMO and to the modernization of the Global Maritime Distress and Safety Systems (GMDSS).  

 

Example of S-124 XML format 

 

Generated from a NIORD unit test: 

 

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

 

S-124 Data Model 

 

Here are xml schema documents used by NIORD.  Is there a later version? 

 

Based on the schema, part of the data model for the message above is pictured: 

 

Figure 3: S124_NWPreamble 

 

[1..1] MRN 
@ provides [0..1] ReferenceType 
El S124 NWpreambleType 
El S 124_lnformationType Type 
El S124_messageSeriesldentifierType 
..1] int 
.1] int 
@ NameOfSeries 
e typeOfWarning 
e warningNumber 
@ year 
@ productionAgency 
@ country 
E] generalCategoryType 
E] generalAreaType 
[1. 
[1. 
[1 
[1. 
[1. 
.1] 
.1] 
*] 
.1] 
string 
Sl 24_typeOfWarningType 
S124 LocalizedTextType 
countryType 
@ messageseriesldentifier [1..1] 
e sourceDate 
@ generalcategory 
@ generalArea 
@ locality 
@ title 
e fixedDateRange 
e affectedcharts 
@ thewarningpart 
[0. 
[0. 
[0. 
[0. 
.1] 
.1] 
.1] 
.1] 
*] 
*] 
*] 
Sl 24_messageSeriesIdentifierType 
date 
general CategoryType 
generalAreaType 
Sl 24_LocalizedTextType 
Sl 24_LocalizedTextType 
fixed DateRangeType 
S124_affectedChartType 
ReferenceType 
El S124_LocalizedTextType 
@ language [0..1] IS0639-3 
@ text 
string 
El fixedDateRangeType 
@ timeOfDayStart [0..1] time 
@ timeOfDayEnd [0..1] time 
@ datestart 
@ dateEnd 
[0..1] S100_TruncatedDate 
[0..1] S100_TruncatedDate 
El S124_affectedChartType 
@ chartAffected 
[0..1] string 
e internationalChartAffected [0..1] string 
@ language 
ReferenceType 
[0..1] IS0639-3 
S 
@ owns 
type 
href 
role 
arcrole 
title 
show 
actuate 
nilReason 
boolean 
typeType 
hrefType 
roleType 
arcroleType 
titleAttrType 
showType 
actuateType 
NilReasonType 
 

Figure 4: S124_NavigationalWarningPart 

 

El S124 Featurewpewpe 
*] 
@ extReferenceld [O. 
[1. 
e geometry 
e areaAffected [0..*] 
.1] 
@ radius 
[0. 
awga Iona 
MRN 
MRN 
PointCurveSurface 
PointCurveSurface 
float 
armn a 
a EPSGType 
El S124_LocalizedTextType 
@ language [0..1] IS0639-3 
@ text 
string 
El fixedDateRangeType 
@ timeOfDayStart [0..1] time 
@ timeOfDayEnd [0..1] time 
@ horizontalDatum [O. 
e datestart 
@ dateEnd 
.1] 
.1] 
.1] 
[0..1] S100_TruncatedDate 
[0..1] S100_TruncatedDate 
@ Subject 
[0. 
@ fixedDateRange [0..*] 
EPSGType 
S124 LocalizedTextType 
fixed DateRangeType 
ReferenceType 
ReferenceType 
@ header 
[1. 
S 
@ owns 
type 
href 
role 
arcrole 
title 
show 
actuate 
nilReason 
boolean 
typeType 
hrefType 
roleType 
arcroleType 
titleAttrType 
showType 
actuateType 
NilReasonType 
 

Are there problems with the S-124 XML schema? 

Based on the Niord schema linked above. 

 

The enumerations generalAreaType, countryType only have European values 

With fixed enumerations how will we accommodate country changes (new countries do appear now and then!). New versions of the schema means software updates so perhaps better to make the schema more flexible now. 

The Type suffix on complex and simple types is unnecessary. Moreover it adds clutter, worsens readability and has an identical effect on code generated from the schema. There is no namespace ambiguity between xsd elements and types! 

The fixedDateRange element looks a bit odd but on inspection of the schema looks to allow for separate specification of a time range within a date range (e.g. daylight hours only for a week, was this really the intent?). TODO Send comment to S-124 CG to ask that the modelling intent be documented in the xsd so that the model itself can be assessed. 

Why does S124.xsd have top-level elements other than DataSet? 

Nit: Subject should be lower case for consistency 

Nit: NameOfSeries should be nameOfSeries for consistency 

 

What limitations are there with the S-124 XML format? 

Browser support (OpenLayers supports GML, others?) 

 

What is the lifecycle of a Navigational Warning? 

Current lifecycle 

The lifecycle of a Navigational Warning (Plain Text) is (in EBNF):  

 

NW ::= PUBLISHED  REPEAT* (CANCELLED REPEAT*)? 

 

That is a message is published (broadcast via Inmarsat-C) and repeatedly broadcast 0 to many times then optionally cancelled (an explicit cancellation message is broadcast). Not all messages are explicitly cancelled, many just stop being broadcast. 

 

So if any change is made to the warning the warning is cancelled and a new one published.  

 

 

S-124 via web API lifecycle 

The lifecycle of a Navigational Warning (S-124 via web api) will be slightly different: 

 

NW ::= PUBLISHED UPDATED* CANCELLED? 

 

Are there any use cases where we would update the S-124 XML (for example a tweak to the GML region) or fix invalid or non-compliant xml but not change the Inmarsat-C broadcast NW? Dave Moten assumes yes! (??). 

 

We should bear in mind that an authoring system for S-124 warning should not have to support the update action (cancellation and republish is always an option). However, the S-124 lifecyle is connected to the Plain Text Inmarsat-c message lifecycle so it may not be desirable to cancel and republish a current NW Plain Text warning where no change in its content occurs (because of a change in GML only for instance)! 

 

What are our auditing requirements? 

 

Ensure that retrieved S-124 message content is immutable. So that if a client accesses a particular url a year ago that url still returns the same content (barring system redesign of course). TODO express this as a requirement. Storage requirements would be pretty small (<1MB a day). 

 

Access logging? 

 


