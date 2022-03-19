* Workflow for this project consisted of full back end development before front end logic was built.

# PIN
### GET ALL PINS
```
const form = new FormData()
form.append('title', 'testing')
form.append('description', 'testing')
form.append('image', 'testing')
form.append('link', 'testing')
form.append('user_id', 1)

fetch('/api/pins/', {
    method: "POST",
    body: form
}).then(res => res.json()).then(data => console.log(data));
```

### UPDATE PIN
```
const form = new FormData()
form.append('title', 'EDITED')
form.append('description', 'EDITED')
form.append('image', 'EDITED')
form.append('link', 'EDITED')
form.append('user_id', 1)

fetch('/api/pins/45', {
    method: "PUT",
    body: form
}).then(res => res.json()).then(data => console.log(data));
```


### DELETE PIN
```
fetch('/api/pins/45', {
    method: "DELETE"
}).then(res => res.json()).then(data => console.log(data));
```

# Boards

### GET ALL BOARDS BY USER
```
fetch('/api/boards/').then(res => res.json()).then(data => console.log(data));
```

### NEW BOARD
```
const form = new FormData()
form.append('name', 'testing')
form.append('user_id', 1)

fetch('/api/boards/', {
    method: "POST",
    body: form
}).then(res => res.json()).then(data => console.log(data));
```

### UPDATE BOARD
```
const form = new FormData()
form.append('name', 'EDITED')
form.append('user_id', 1)

fetch('/api/boards/12', {
    method: "PUT",
    body: form
}).then(res => res.json()).then(data => console.log(data));
```

### DELETE BOARD
```
fetch('/api/boards/12', {
    method: "DELETE",
}).then(res => res.json()).then(data => console.log(data));
```

# Pin and Board Associations
### ADD PIN TO BOARD
```
fetch('/api/boards/pin-board/', {
    method: "POST",
        headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify({
        pin_id: 1,
        board_id: 13
    })
}).then(res => res.json()).then(data => console.log(data));
```

### DELETE PIN ON BOARD
```
fetch('/api/boards/pin-board/', {
    method: "DELETE",
        headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify({
        pin_id: 1,
        board_id: 13
    })
}).then(res => res.json()).then(data => console.log(data));
```


### Testing cascade delete Pin 
1. new pin successfully created X
2. Associate it to a board X
3. Delete the pin and check if it still on board X





