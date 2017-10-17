# RESTful API
The API is a RESTful one. Request and response data are all in JSON format.

**API Root URL:** `https://morning-springs-84372.herokuapp.com/`

## Door Server
| URL | Description | Input | Output |
| --- | --- | --- | --- |
| `POST /canAccessDoor` | The endpoint to check if a user can access a specific door | `matricNum, OTP, doorId` | `canAccess` |

## Android client
| URL | Description | Input | Output |
| --- | --- | --- | --- |
| `POST /secretKey` | The endpoint that the Android app should call after the user has successfully logged in. This endpoint will verify the user's indentity, query for the modules taken by the user, and return a secretKey for OTP | `authToken, matricNum` | `secretKey` | 