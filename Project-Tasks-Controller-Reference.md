## ProjectTasksController Reference

### Model
    {
        id: int,
        title: string,
        author: string,
        RoomId: int,
        estimate: int
    }


### GET /api/tasks
Returns a list of all tasks

### GET /api/tasks/{taskId}
Returns a task by given **taskId**

### PUT /api/tasks
Adds a new task to the database and returns the newly created object. Required parameters:
- title
- roomId

### POST /api/tasks/{taskId}/status/{statusName}
Updates a status of a task. It uses provided **taskId** to find a task and **statusName** to assign proper status. Available statuses (case insensitive):
- unestimated (**default**)
- voting