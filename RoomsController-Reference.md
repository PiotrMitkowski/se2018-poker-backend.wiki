## RoomsController Reference

### Model
    {
        id: int,
        name: string,
        link: string
    }


### GET /api/Rooms
Returns a list of rooms

### PUT /api/Rooms
Adds a new room to the database and returns the newly created object. Only **name** parameter is required.