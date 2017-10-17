# RESTful API
The API is a RESTful one. Request and response data are all in JSON format.

**API Root URL:** `https://morning-springs-84372.herokuapp.com/`

## Door Server
| URL | Description | Input | Output |
| --- | --- | --- | --- |
| `POST /can_access_door` | The endpoint to check if a user can access a specific door | `matricNum, otp, doorId` | `canAccess` |

## Android client
| URL | Description | Input | Output |
| --- | --- | --- | --- |
| `POST /register_user` | The endpoint that the Android app should call after the user has successfully logged in. This endpoint will verify the user's indentity, register the user in the system, and return a secret_key | `IVLE_auth, IVLE_id` | `secret_key` | 