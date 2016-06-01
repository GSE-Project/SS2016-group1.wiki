# Prerequisite
* server application should be running on localhost:8081 or any other address. For later case, you have to change the URL accordingly.
* **_Poster_** plugin for Firefox.

> _For this tutorial, my server is running on localhost:8081 and Firefox is used_

## Testing GET methods
* for the GET method simply go to the desired URL/s through the browser which should show the result in the JSON.
e.g to get all buses `http://localhost:8081/oasp4j-sample-server/services/rest/linemanagement/v1/busses/`

![output depicted here]( https://raw.githubusercontent.com/GSE-Project/SS2016-group1/master/getAllBuses.PNG )

## Testing POST methods
* `ctrl` + `alt` + `p` will open the poster plugin:
1.  write the URL for the post method in my case it is `http://localhost:8081/oasp4j-sample-server/services/rest/linemanagement/v1/updateBusStatus/2/3`
2. the parameters will also incorporated in URL. for this example, we want to update bus status so bus, with _id 2_ will have new _lineId 3_.
3. specify the content type which is _application/json_ in our case.
4. click the _Post_ button and it should look like following:

![should be as follows](https://raw.githubusercontent.com/GSE-Project/SS2016-group1/master/postUpdateBusStatus.PNG)

If you closely look at the GET example above we have _id:2_ with _lineId:1_ i.e., changed to 3 as you can see in 2nd line of the result below.

![after post request result](https://raw.githubusercontent.com/GSE-Project/SS2016-group1/master/postResult.PNG)