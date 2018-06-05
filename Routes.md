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
| POST            | /api/users    | create a user |


## Locations
| Method          | Path          | Description |
| --------------- | ------------- | ------------|
| GET             | /api/listings/|    |
| GET  | /api/listings/:listingId |    |
| post           | /api/listings  |    |
| patch | /api/listings ??? |

## Reviews
| Method          | Path          |
| --------------- | ------------- |
| post                |  /api/reviews             |
| delete | /api/reviews |

## Bookings
| Method          | Path          |
| --------------- | ------------- |
|  post               |    /api/bookings           |
| delete | /api/bookings |