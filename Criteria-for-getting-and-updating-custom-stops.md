## Getting custom stop data with reference to lineId

Since a bus driver fetching custom stop data for his line will only be interested in certain custom stops, i.e. those he did not already reject and that are not accepted yet, the server applies filter methods. The criteria for filtering are explained here.

If a bus driver sends a request for custom stops with his lineId and his busId, only custom stops that satisfy one of the following will be forwarded to the bus driver:

Filtering criteria                      |context
----------------------------------------|-------
`status==1 && busId not in rejectingBus`|The custom stop has not been accepted yet and the bus driver has not rejected it.
`status==2 && acceptingBus==busId`      |The bus driver has accepted the custom stop.
`status==6 && acceptingBus==busId`      |The bus driver has accepted the custom stop, but it has been cancelled.


## Updating a custom stop

Also status updates of a custom stop should not be possible in general; for example, a custom stop which has been rejected, should not be acceptable, or an accepted custom stop should not be accepted again. The general rules for status updates are explained here.

Consider a bus driver with given busId and lineId sends a new status. Depending on prerequisites and the status sent, the following updates will be executed:

Updated Status|Filtering criteria                                   |Changes in data base               |Context
--------------|-----------------------------------------------------|-----------------------------------|---------------
2             |`status==1`                                          |`status=2; acceptingBus=busId`     |Status was pending, bus accepts the custom stop
3             |`status==1 && rejectingBus.length==#busses on lineId`|`rejectingBus.add(busId); status=3`|Status was pending, bus rejects the custom stop and all other busses on this line also rejected it.
3             |`status==1 && rejectingBus.length!=#busses on lineId`|`rejectingBus.add(busId)`;         |Status was pending, bus rejects the custom stop, but other busses have not rejected it yet.
4             |`status==2 && acceptingBus==busId`                   |`status=4`                         |Bus accepted the custom stop and marks it as complete.
5             |`status==2 && acceptingBus==busId`                   |`status=5`                         |Bus accepted the custom stop and marks it as not shown up.
6             |-                                                    |`status=6`                         |The custom stop is cancelled