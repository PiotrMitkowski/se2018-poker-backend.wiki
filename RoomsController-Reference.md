## RoomsController Reference

### Model
    {
        id: int,
        name: string,
        link: string
    }


### GET /api/Rooms
Returns a list of rooms

### GET /api/Rooms/{roomId}
Returns a room by given id

### GET /api/Rooms/{roomId}/tasks
Returns a list of tasks assigned to given **roomId**

### PUT /api/Rooms
Adds a new room to the database and returns the newly created object. Only **name** parameter is required.