# Boiler Template
`{
    "type": String,
    "data": {
        "dateText": ,
        "blocks": [
        ]
    }
}`

_"type"_<br>
Type: String<br>
Options:<br>
`overview`<br>
`personalised`<br>
Required: Yes

_"data"["dateText"]_ (Overview) <br>
Type: String<br>
Required: Yes

_"data"["dateText"]_ (Personalised) <br>
Type: String<br>
Details: Name of the person<br>
Required: Yes

## heading (Universal)
`{"type": "heading", "text": String}`

_"text"_<br>
Type: String<br>
Required: Yes

## recessBlock (Overview)
`{"type": "recessBlock", "active": Boolean, "blocks": List}`

_"blocks"_<br>
Type: List<br>
Required: Yes

_"active"_<br>
Type: Boolean<br>
Required: Yes

### Underlings ("blocks")

**recessTitle**<br>
`{"type": "recessTitle", "colour": Void, "text": String}`

_"colour"_<br>
Type: Bootstrap 5 badge background colour<br>
Required: Yes

_"text"_<br>
Type: String<br>
Required: Yes

**dutySpots**<br>
`{"type": "dutySpots", "title": String, "text": String}`

_"title"_<br>
Type: String<br>
Required: Yes

_"text"_<br>
Type: String<br>
Required: Yes

## morningBlock (Overview)
`{"type": "morningBlock", "blocks": List}`

_"blocks"_<br>
Type: List<br>
Required: Yes

### Underlings ("blocks")

**flagRaisingDuty**<br>
`{"type": "flagRaisingDuty", "singaporeFlag": String, "schoolFlag": String}`

_"singaporeFlag"_<br>
Type: String<br>
Required: Yes

_"schoolFlag"_<br>
Type: String<br>
Required: Yes

**dutySpots**<br>
`{"type": "dutySpots", "title": String, "text": String}`

_"title"_<br>
Type: String<br>
Required: Yes

_"text"_<br>
Type: String<br>
Required: Yes

## personalisedBlock (Personalised)
`{"type": "personalisedBlock", "today": Boolean, "blocks": List}`

_"today"_<br>
Type: Boolean<br>
Required: Yes

_"blocks"_<br>
Type: List<br>
Required: Yes

### Underlings ("blocks")

**personalisedBlockText**<br>
`{"type": "personalisedBlockText", "text": String}`

_"text"_<br>
Type: String<br>
Required: Yes

**personalisedBlockTitle**<br>
`{"type": "personalisedBlockTitle", "text": String}`

_"text"_<br>
Type: String<br>
Required: Yes

**personalisedFlagDuty**<br>
`{"type": "personalisedFlagDuty", "text": String},`

_"text"_<br>
Type: String<br>
Required: Yes

**personalisedMorningDuty**<br>
`{"type": "personalisedMorningDuty", "text": String}`

_"text"_<br>
Type: String<br>
Required: Yes

**personalisedRecessDuty**<br>
`{"type": "personalisedRecessDuty", "colour": String, title": String, "text": String}`

_"title"_<br>
Type: String<br>
Required: Yes

_"colour"_<br>
Type: Bootstrap bg colours<br>
Required: Yes

_"text"_<br>
Type: String<br>
Required: Yes