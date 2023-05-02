### Telemetry Event Types

* Start, End
* Interact
* Impression
* Audit


### Telemetry Event Structure 

All events follow a common data structure, though the event data structure (“edata”) differs for each event. The complete data structure is as follows:

```json

{
  "eid": "Required: Event_type",
  "ets": "Required: Epoch timestamp of event",
  "ver": "Required: Version of the event data structure",
  "mid": "Required: Unique message ID",
  "actor": {
    "id": "Required: id of the actor",
    "type": "Required: User, System etc"
  },
  "context": {
    "pdata": { //optional
      "id": "Required: unique id assigned to that component which produced the data",
      "ver": "Optional: version of the build"
    },
    "env": "Required: which env create the event",
    "sid": "Required: session id"
  },
  "object": { // optional
    "id": "Required. Id of the object",
    "type": " Required. Type of the object. Example - Dataset, MasterDataset, Metric etc",
    "ver": "Optional. version of the object Ex - 1.0.0"
  },
  "edata": {}
}

```

**Note**:

All events have the same structure with only difference in edata structures.
All events have unique event codes i.e., (IDs).

### Impression

```json
{
  "edata": {
    "type": "Required. Impression type (list, detail, view, edit, workflow, search)",
    "subtype": "Optional. Additional subtype. 'Paginate', 'Scroll'",
    "pageid": "Required: Unique page id",
    "uri": "Required. Relative URL of the content"
  }
}
```

### Interact

```json
{
  "edata": {
    "id": "Required. Resource (button, screen, page, etc) id on which the interaction happened",
    "type": "Required. Type of interaction CLICK, TOUCH,DRAG,DROP,PINCH",
    "ver": "1.0.0"
  }
}

```

### Audit

```json

{
  "edata": {
    "state": "Optional: Current State",
    "prevstate": "Optional: Previous State",
    "props": [
      "Required: Updated Properties"
    ]
  }
}

```

### Session Start, End

```json
{
  "edata": {
    "type": "Required. app, session",
    "duration": "Optional. Time taken to initialize/start",
    "pageid": "Optional. Page/Stage id where the start has happened."
  }
}

```

<b id="docs-internal-guid-629d3862-7fff-8909-d522-ae5768a97a94" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">

Entity | Actions | Type / id for Edata
-- | -- | --
chart/report | filter | "chart:filter"
alert | contact supportresolve | "alert:contactSupport""alert:resolve"
dataset (create) | add transformationadd denormdelete transformationdelete denormpublishetc | "dataset:create:add:transformation""dataset:create:add:denorm""dataset:create:delete:transformation""dataset:create:delete:denorm""dataset:create:publish"
dataset (edit) | add transformationadd denormdelete transformationdelete denormpublishetc | "dataset:edit:add:transformation""dataset:edit:add:denorm""dataset:edit:delete:transformation""dataset:edit:delete:denorm""dataset:edit:publish"etc

</div></b>


### Page ID Example

```json
{
   home: {
       home: "home"
   },
   metrics: {
       infra: "metrics:infra",
       api: "metrics:api",
       ingestion: "metrics:ingestion",
       processing: "metrics:processing",
       storage: "metrics:storage"
   },
   dataset: {
       create: "dataset:create",
       edit: "dataset:edit"


   },
   masterDataset: {
       create: "masterDataset:create",
       edit: "masterDataset:edit"
   }
}

```


