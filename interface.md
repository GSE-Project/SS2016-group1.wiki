## interface meeting 

### participants
    Mohammad Baniasad(G1)
    Charel Irrthum(G3)

Clarifying interfaces 
***

## update bus status and realtime data
the senario would be:  
1. driver gets into the bus    
2. uses the device to select the bus //bus_id here  
3. uses the device to select the line //line_id  
first Post request would be sent to server with following data  

            ./updateBusStatus   
            {
                "Line_id":number,
                "bus_id" :number 
                //,"driving" : true   -- in the future itterations there may be more data
            }

the result for this post request would be the standard 200 for the successfull update
if the responce is something else will retry

404 not found   
500 server error   
show error  
to be clarified with client.   


***

device would send Post request for updating realTimeData for the bus in different intervals

        ./realTimeData
        {
            "bus_id":number,
            "position":{ "type": "Point", "coordinates": [-12.4203, 11.968046] }
            "timeStamp":1098174234000
        }

---
using geojson for positioning is not confirmed yet.