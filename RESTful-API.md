# RESTful API
The API is a RESTful one. Request and response data are all in JSON format.

**API Root URL:** `https://morning-springs-84372.herokuapp.com/`

## Door Server
| URL | Description | Input | Output | HTTP Codes |
| --- | --- | --- | --- | --- |
| `POST /can_access_door` | The endpoint to check if a user can access a specific door | `door_id, IVLE_id, otp` | `result` | `200`: successful, `400`: invalid OTP |

## Android client
| URL | Description | Input | Output | HTTP Codes |
| --- | --- | --- | --- | --- |
| `POST /register_user` | The endpoint that the Android app should call after the user has successfully logged in. This endpoint will verify the user's indentity, register the user in the system, and return a secret_key | `IVLE_auth, IVLE_id` | `secret_key` | `200`: successful, `401`: invalid identity, `403`: user is already registered |

## Extra fields in responses
### Good response
HTTP Code: 200 (refer to each endpoint's specification for a detailed description)
The JSON response contains whatever is supposed to be returned by the endpoint. In addition, a `"success": true` field is  included in the response.

### Bad response
Bad requests from the client are handled generally in the manner described below.

HTTP Code: 40X (refer to each endpoint's specification for a detailed description)
JSON response:
```json
{
  "success": false
}
```