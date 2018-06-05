# Lordbnb routes

### Frontend routes
* `/login`
* `/signup`
* `/users/:id` - user profile
* `/locations` - homepage/all of the locations
* `/locations/:locationId` - specific location
* `/users/:userId/bookings` - all of the user's upcoming trips


# API Endpoints
## Users
| Method          | Path          | Description |
| --------------- | ------------- |-------------|
| GET             | /api/users    | access a user profile |
| POST            | /api/users    | sign up user |


## Locations
| Method          | Path          | Description |
| --------------- | ------------- | ------------|
| GET             | /api/locations/|  All locations  |
| GET  | /api/locations/:locationId | View specific location  |
| POST           | /api/locations  | create listing |
| PATCH            | /api/locations/:locationId | update listing |

## Reviews
| Method          | Path          | Description |
| --------------- | ------------- |-------------|
| GET             | /api/locations/:locationId/reviews |   create review  |
| POST            | /api/locations/:locationId/reviews |   create review  |
| DELETE          | /api/locations/:locationId/reviews/review:id  |   delete review   |

## Bookings
| Method          | Path          | Description  |
| --------------- | ------------- |--------------|
|  GET           | /api/bookings |  view booking |
|  POST           | /api/bookings |  create booking |
| PATCH          | /api/bookings | edit booking |
| DELETE          | /api/bookings | cancel booking |