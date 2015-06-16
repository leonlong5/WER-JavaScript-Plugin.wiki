Event Payload

Each event has its unique payload and has a common payload shared with all other events. 

`Shared payload{`  
    `'ReportFrom'	        : "http://localhost:3000/",`  
    `'SubSessionId'  	: "e4f7f591-b1de-455f-a50d-ae7bfa022bed",`  
    `'AppType'      	: "Desktop",`  
    `'AppId'         	: "Watchable",`  
    `'TimeStamp'     	: 1433358067009,`  
    `'TimeZone'     	: 420,`  
    `'UserAgent'     	: "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_10_3) AppleWebKit/537.36 (KHTML, like Gecko)         Chrome/43.0.2357.81 Safari/537.36",`  
    `'ZipCode'       	: zipCode,`  
    `'DeviceType'	        : 'Desktop'`  
`};`

`AppStart payload`  
`{`  
            `'eventType'             	: “LifeCycle”,`  
            `'eventName'             	: “appStart”,`  
            `'deviceId'              	: “8e36802a-74fc-423d-8b2e-c360c0c72b23”,`  
            `'trackingSessionId' : “ae58578c-fb4b-49f9-8edc-5fc97abeae68”,`  
            `'userId'                	: “88147”,`  
            `'ipAddress'             	: “50.79.215.41”`  
  `};`


`AppEnd payload`  
`{`  
           `'eventType'             	: “LifeCycle”,`    
            `'eventName'             	: “appEnd”,`  
            `'deviceId'              	: “8e36802a-74fc-423d-8b2e-c360c0c72b23”,`  
            `'trackingSessionId' : “ae58578c-fb4b-49f9-8edc-5fc97abeae68”,`  
            `'userId'                	: “88147”,`  
            `'ipAddress'             	: “50.79.215.41”`  
`};`


`HeartBeat  payload`  
`{`  
            `'eventType'             	: “HeartBeat”,`  
            `'eventName'             	: “heartBeat”,`  
            `'deviceId'              	: “8e36802a-74fc-423d-8b2e-c360c0c72b23”,`  
            `'trackingSessionId' : “ae58578c-fb4b-49f9-8edc-5fc97abeae68”,`  
            `'userId'                	: “88147”,`  
            `'ipAddress'             	: “50.79.215.41”`  
`};`

`Click event payload`  
`{`  
            `'eventType'             	: “UserAction”,`  
            `'eventName'             	: “click”,`  
            `'fromContextUrl'     : “http://localhost:3000/”,`  
            `'destination'             	: “http://localhost:3000/channels”,`  
            `'coordinate_x'           : “351”,`  
            `'coordinate_y'           : “29”,`  
            `'path'             	: “/channels->main-menu->header clearfix->header_container_left->section_container clearfix->top->userBarView->user_bar_holder->headerView->header-content-wrap->true”,`  
            `'deviceId'              	: “8e36802a-74fc-423d-8b2e-c360c0c72b23”,`  
            `'trackingSessionId' : “ae58578c-fb4b-49f9-8edc-5fc97abeae68”,`  
            `'userId'                	: “88147”,`  
            `'ipAddress'             	: “50.79.215.41”`  
  `};`