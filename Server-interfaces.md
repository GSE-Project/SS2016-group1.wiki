## contents of this file is matched against [here](https://docs.google.com/document/d/1LL0F1tsIlWqXDqtXgYbRKmjeMw6twKY9EUM0S5cA22o/edit#) 

***
##DB data types
String := varchar(255)    
Number := bigint   
timeStamp :=  standard unix timestamp    
Double := double   (values will be rounded to 6 decimal places. gps tools are accurate to 6 decimal placess )
Time := Time
***

##Interfaces:

./busses

    {
	"busses":[{
		"id":number,
		"numberPlate":"string",
                "lineId":"BigInt",
		"color":"string",
		"picture":"string"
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

./busses/:id     -- :id means the ':id' is dynamic and will be replaced by a number which would be interpreted as the id parameter.   

        {
        	"position":{ "type": "Point", "coordinates": [-12.4203, 11.968046] },
	        "delay":"int" 
        }


Post  ./realTimeData

        {
            "busId":number,
            "position":{  "type": "Point",    "coordinates": [double , double]  }
            "timeStamp":timeStamp
        }


POST ./updateBusStatus   

        {
            "lineId":number,
            "busId" :number 
        }        