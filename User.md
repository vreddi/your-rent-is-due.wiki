Represents the user that is logged in the application.

## Schema
| Property   | Type    | Description                                                              |
|------------|---------|--------------------------------------------------------------------------|
| _id        | GUID    | Unique identifier for the user.                                          |
| firstName  | String  | First name of the user.                                                  |
| lastName   | String  | Last name of the user.                                                   |
| email      | String  | Email address associated with the user account.                          |
| password   | String  | User credential secret used to access the service.                       |
| profileImg | Image   | Base64 encoding of the user profile image.                               |
| isAdmin    | Boolean | Flag marking the user as an admin account providing elevated privileges. |

## GraphQL Interaction Schema
### UserType
| Property   | Type            | Description                                     |
|------------|-----------------|-------------------------------------------------|
| _id        | NonNull(ID)     | Unique identifier for the user.                 |
| firstName  | String          | First name of the user.                         |
| lastName   | String          | Last name of the user.                          |
| email      | NonNull(String) | Email address associated with the user account. |
| profileImg | ProfileImgType  | Base64 encoding of the user profile image.      |

### UserInputType
| Property   | Type            | Description                                     |
|------------|-----------------|-------------------------------------------------|
| firstName  | String          | First name of the user.                         |
| lastName   | String          | Last name of the user.                          |
| email      | NonNull(String) | Email address associated with the user account. |
| profileImg | ProfileImgType  | Base64 encoding of the user profile image.      |

### ProfileImgType
| Property    | Type   | Description                                |
|-------------|--------|--------------------------------------------|
| data        | String | Image data type.                           |
| contentType | String | Base64 encoding of the user profile image. |