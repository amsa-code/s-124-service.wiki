@davidmoten is proposing the API below that should be evaluated using the Navigational Warnings Service Requirements. This is a draft that will be evolved as information appears in the requirements section (especially use cases, data model, lifecycle, communications restraints).  

A REST API with the following endpoints: 

**/nw/v1/messages**

* Supports JSON format (?) 
* Returns the list of message ids that are valid for the current timestamp. This will include all messages whose validity period (the period during which the NW applies) includes the current time and should include messages that have been cancelled. Example in JSON format: 

```json
[{"id":"INC1234",  
  "msgId":"INC1234v1",
  "title": "AUSCOAST 180/15", 
  "last-updated": "2018-04-23T18:25:43.511Z", 
  "status": "PUBLISHED" }, 
 {"id":"D1245", 
  "msgId":"D1245v1",
  "title": "DISTRESS 2017/220", 
  "last-updated": "2018-04-23T18:26:12.511Z", 
  "status": "CANCELLED" }] 
 ```
* depending on the number of concurrently valid messages it may be a good idea for efficiency reasons (bandwidth) to include a parameter `updatedSince` which will only include messages that are current and that have been updated since the given timestamp. In this situation if a message ceases to be published it may be a good idea to change its status to CANCELLED or similar and ensure that change is recorded in the messages returned by this method for a period after expiration (say 24 hours). If we didnt' do this then a client using the `updatedSince` might miss that the message had been pulled.
* `msgId` is the id used to retrieve the message content. Its existence is driven by a desire to leave all versions of the msg unchanged (and addressable) and the presumed fact that S-124 web service publications are mutable. The ability to access previous versions of the message should be an explicit requirement. 
* Note that the above example is about 105 characters per message. A sample in the Australian region found 25 currently valid messages for early April 2018. For this sample the response size would be 25 x 105 bytes = 2.6KB. 
* Note also that TLS overhead for HTTPS calls will need to be considered in our bandwidth calculations. If the API implementation has session support then the initial handshake has TLS overhead of ~6KB and subsequent calls about 330B. Without session support each call incurs TLS overhead of ~6KB ([source](http://netsekure.org/2010/03/tls-overhead/)).
* The presence of fields in the messages response should be individually justified in the light of requirements.   
* Other field candidates for inclusion are *valid-to*, *bounding-box* (more?). The primary factors determining the presence of other fields are bandwidth constraints and the expected number of concurrently valid messages.  
* The *title*, *valid-to* and *bounding-box* fields may all be used by a client to avoid the more expensive loading of full message details (TODO provide message size stats). Moreover, the *bounding-box* field may be used by more primitive clients so that the complex objects presented in GML don't need to be consumed (However, there is a *boundedBy* element in the S-124 XML sample below that may serve that purpose if sufficiently constrained). 
* Depending on the lifecycle of NW messages (does every change to a S-124 XML message involve cancellation and then publishing a new one?) it might not be necessary to include the *last-updated* field.  

**/nw/v1/messages/{msgId}**

* `msgId` path parameter is of type String 
* Supports S-124 XML format ( others? S-124 CG only working on XML format?) 
* Returns a single S-124 XML message for a single message id (INC1234 in the example above) 
* Here's an example response S-124 XML message taken from a niord unit test (3049 characters including whitespace, ~2000 without=2K). TODO Dave Moten does not know yet what an average message size might be for the Australian region for example. 
* The schema for this XML message needs to be reviewed (and where is it?). 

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