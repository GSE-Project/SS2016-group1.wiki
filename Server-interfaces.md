## contents of this file is matched against [here](https://docs.google.com/document/d/1LL0F1tsIlWqXDqtXgYbRKmjeMw6twKY9EUM0S5cA22o/edit#) 

***
##DB data types
String := varchar(255)    
Number := bigint   
timeStamp :=  standard unix timestamp    
Double := double   (values will be rounded to 6 decimal places. gps tools are accurate to 6 decimal placess )
Time := Time    

for data values that are mentioned to follow standard values check [server standard values](https://github.com/GSE-Project/SS2016-group1/wiki/server-standard-values)
***

##Interfaces:

./busses

    {
	"busses":[{
		"id":number,
		"numberPlate":"string",
		"lineId":number,
		"color":"string",
		"picture":"string",
		"totalSeats":Number
    }],
	"timeStamp":1098174234000
    }

./lines

       {
           "lines":[{
               "id": number,
               "name": "string",
               "routeId": "number",
               "busses": [BigInt , BigInt, ...]
               }],
       "timeStamp": timeStamp
       }

./routes

        {
            "routes": [
                {
                    "id": "number",
                    "route": {
                            "type": "LineString",
                            "coordinates": [
                                [
                                    double,
                                    double
                                ],
                                ...
                            ]
                    }
                }
            ],
            "timeStamp": Timestamp
        }
        
./stops 
            
            {
                "stops":[{
                    "id":bigInt, 
                    "name":"string",
                    "lines":[{"id":"string"}],
                    "location":{"type": "Point", "coordinates": [double, double] },
                    "Schedule":[{
                        “lineName”: “string”,
                        "lineId":bigInt,
                        "arrivingTime": Time, // "01:01:01" ”HH(24):mm:F”
                        },
                        ...]
                    }],
                    "timeStamp":timestamp
            }

./update

        {
            "busses":1098174234000,
            "lines":1098174234000,
            "routes":1098174234000,
            "stops":1098174234000
        }

./busses/{id}        

        {
        	"position":{ "type": "Point", "coordinates": [-12.4203, 11.968046] },
                "takenSeats":number,
	        "delay":"int" 
        }


Post  ./realTimeData

        {
            "busId":number,
            "position":{  "type": "Point",    "coordinates": [double , double]  },
            "takenSeats":number,
            "timeStamp":timeStamp
        }


POST ./updateBusStatus   

        {
            "lineId":number,
            "busId" :number 
        }        

##custom stop interfaces

POST ./customStops. --has return value as described [rfc7231](https://tools.ietf.org/html/rfc7231#section-4.3)

        {
            "lineId": number,
            "pickUpTime": linuxTimeStamp , ---1098174234000 
            "location": {  "type": "Point",    "coordinates": [double , double]  },
            "numberOfPersons": number,
            "deviceId": string,
            "info": {
                "name": "string",
                "address": "string",
                "assistance": [number,number...]
            }
        }


GET /customStops?requestId={request_id}&deviceId={device_id}   
will return a list of customStops with deviceId and requestId as given.

GET ./customStops?requestId={request_id}
will return a list of customStops with requestId as given.

GET ./customStops?deviceId={device_id}
will return a list of customStops with deviceId as given.

GET ./customStops?lineId={lineId}&busId={busId}
will return a list of all custom stops which fulfil the criteria as given [here.](https://github.com/GSE-Project/SS2016-group1/wiki/Criteria-for-getting-and-updating-custom-stops)

Output will be of the form:

        [
        {
            "id":number,
            "lineId": number,
            "acceptingBus": number,
            "pickUpTime": linuxTimeStamp , //1098174234000 
            "location": {  "type": "Point",    "coordinates": [double , double]  },
            "numberOfPersons": number,
            "deviceId": string,
            "status": number //following standard s1 in server
            "info": {
                "name": "string",
                "address": "string",
                "assistance": [number,number...] //following standard s2 in server
            }
        },...
        ]


Post /customStops/{customstopId}   
updating the a customStatus object's status. 

        {
            "status":number,//following standard s1 in server
            "busId":number
        }
