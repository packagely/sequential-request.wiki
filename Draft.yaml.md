Welcome to the sequential-request wiki!

```yaml

# INSIDE CODE (HARDCODED)
- VERSION: 0.0.1
  DEFAULT:
    DEBUG: false
    CHECK: = $.RESPONSE.STATUS_CODE < 300
    HEADERS:
      Cache-Control: no-cache
    MERGE_CONTEXT: true
    MERGE_PATH: = $.RESPONSE



- VERSION: 0.0.1
  ENV:
    - SYSTEM: e4d
      MATERIAL: MAT1
      EQUIPMENT: Equipment1
      USERNAME: $.ENV.USERNAME
      PASSWORD: mypassword

    - SYSTEM: e4t
      MATERIAL: MAT1inE4T
      EQUIPMENT: Equipment1
      USERNAME: myusername
      PASSWORD: mypassword

    - SYSTEM: fgd
      MATERIAL: MAT3inFGD
      EQUIPMENT: Equipment3
      USERNAME: myusername
      PASSWORD: mypassword
  BASE_URL: https://asdfasfd

  DEFAULT:
    CHECK: true
    HEADERS:
      Cache-Control: no-cache

  WEBHOOK: :D

  DEFAULT_POST:
    DEBUG: req-header,req-body,res-header,res-body
    CHECK:
      - = $.STATUS_CODE < 300
      - = $.HeaderSet.NetValue > 0
    HEADERS:
      Content-Type: application/json
  DEFAULT_GET:
    DELAY: 1000


- GET: QUOTATION_SRV/
  HEADERS:
    Accept: "*/*"
    x-csrf-token: Fetch
  CHECK: = $.RESPONSE.STATUS_CODE
  DELAY: 1000
  MERGE_CONTEXT: false
  MERGE_PATH: = $.RESPONSE.d


- POST: QUOTATION_SRV/HeaderSet
  HEADERS:
    Accept: application/json
    x-csrf-token: = $.RESPONSE.HEADERS."X-CSRF-TOKEN"
    sap-contextid: = $.RESPONSE.HEADERS."SAP-CONTEXTID"
  BODY: {}



- PUT: QUOTATION_SRV/HeaderSet
  HEADERS:
    Accept: application/json
    x-csrf-token: = $.RESPONSE.HEADERS."X-CSRF-TOKEN"
    sap-contextid: = $.RESPONSE.HEADERS."SAP-CONTEXTID"
  BODY:
    Orderguid: = $.Orderguid


- POST: QUOTATION_SRV/ItemSet
  HEADERS:
    Accept: application/json
    x-csrf-token: = $.RESPONSE.HEADERS."X-CSRF-TOKEN"
    sap-contextid: = $.RESPONSE.HEADERS."SAP-CONTEXTID"
  BODY:
    Orderguid: = $.Orderguid
  SET:
    Itemguid1: = $.Itemguid


- POST: QUOTATION_SRV/ItemSet
  HEADERS:
    Accept: application/json
    x-csrf-token: = $.RESPONSE.HEADERS."X-CSRF-TOKEN"
    sap-contextid: = $.RESPONSE.HEADERS."SAP-CONTEXTID"
  BODY:
    Orderguid: = $sum($.Orderguid)
  SET:
    Itemguid1Response: = $.RESPONSE
  SAVEAS: deneme.json





----------------------------------------------------------------------------------------

- PUT: QUOTATION_SRV/ItemSet
  HEADERS:
    Accept: application/json
    x-csrf-token: = $.RESPONSE_HEADERS."X-CSRF-TOKEN"
    sap-contextid: = $.RESPONSE_HEADERS."SAP-CONTEXTID"
  BODY:
    Orderguid: = $.Orderguid
    Itemguid: = $.Itemguid1
    Matnr: 123



function (param: string | string[]) {
  const checkList = [].concat(param);
}
# - GET: QUOTATION_SRV/
#   HEADERS:
#     Authorization: Basic ZWluZWw6S2FyZWwxMjM=
#     sap-contextid-accept: header
    # sap-contextid: = $.RESPONSE_HEADERS."SAP-CONTEXTID"
    # x-csrf-token: = $.RESPONSE_HEADERS."X-CSRF-TOKEN"


# - GET: QUOTATION_SRV/
#   HEADERS:
#     Accept: application/json
#     Authorization: Basic ZWluZWw6S2FyZWwxMjM=
#     sap-contextid-accept: Header
#     sap-contextid: = $.RESPONSE_HEADERS."SAP-CONTEXTID"
#     x-csrf-token: = $.RESPONSE_HEADERS."X-CSRF-TOKEN"

# - GET: QUOTATION_SRV/


# - GET: QUOTATION_SRV/HeaderSet
#   BODY: {}



- GET: abca.com
- VERSION: 0.0.1
  BASE: https://e4d.fit-global.com/sap/opu/odata/fglr/
  INITIAL_CONTEXT:
    a: 3
    b: 5
    Guid: 123-345
  DEFAULT_DELAY: 2000
  DEFAULT_CHECK: = $.STATUS_CODE < 300
  DEFAULT_HEADERS:
    ALL:
      Authorization: Basic ZWluZWw6S2FyZWwxMjM=
      Cache-Control: no-cache
      User-Agent: seqreq
      Accept-Language: en
      sap-client: "300"
      x-csrf-token: = $.RESPONSE_HEADERS."X-CSRF-TOKEN"
      sap-contextid-accept: Header
      sap-contextid: ""
    GET:
      x-csrf-token: Fetch
    WEBHOOK: :D

      # sap-contextid: SID:ANON:s4hanad_E4D_00:00PXeFN3RaySf3Y19AYPLH4r2nFZGGmv0ORxCbgB-NEW
      # sap-contextid: = $.RESPONSE_HEADERS."SAP-CONTEXTID"
      # X-CSRF-TOKEN: d4U835ZLOEy7HyR0uZ7W6w==
  #     Accept: application/json
  #     Content-Type: application/json



```