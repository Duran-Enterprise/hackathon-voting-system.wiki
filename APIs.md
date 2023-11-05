# BACKEND APIs

## GET ALL POLLS
This api is primarily used for getting all the results from a given poll.

     GET /api/v1/polls       


<h3>Response</h3>

Returns | Description
-- | --
status | Represents the status of the request
message  | Message from the server.
data  | Returns an array of poll objects.


<h3>Example Usage</h3>   
   
```javascript
const polls = await fetch('/api/v1/polls').then((data) => data.json());
const pollList = polls.data;
```

<h3>Example Response</h3>   
    
```javascript
{
    "status": "success",
    "message": "Polls retrieved successfully.",
    "data": [
        {
            "id": 1,
            "pollDescription": "Who will win this Hackathon?"
        },
        {
            "id": 2,
            "pollDescription": "What is the best language?"
        }
    ]
}

```

