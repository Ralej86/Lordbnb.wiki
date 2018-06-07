my sample state  
```javascript
{  
  entities: {  
    users: {
      1: {
        id: 1
        name: 'Aragorn'
        email: 'aragorn@sample.com'
        imageUrl: '/'
      },
      3: {
        id: 3
        name: 'Legolas'
        email: 'legolas@sample.com'
        imageUrl: '/'
      },
      8: {
        id: 8
        name: 'Sauron'
        email: 'sauron@sample.com'
        imageUrl: '/'
      }
    },
    locations: { 
      1: {  
        id: 1
        name: 'Mount Doom'
        description: 'Large fiery volcano, great forging material'
        price: 200
        guests: 20
        rooms: 1
        beds: 1
        bathroom: 1
        latitude: 552.0
        longitude: 358.5
        imageUrl: '/' 
        userId: 8   
      }
    },
    reviews: {  
      id:  1
      body: 'This place is pure evil' 
      userId: 1
      locationId: 1 
    },
    bookings: {  
      id: 1 
      cost: 400 
      checkIn: '04/20/18' 
      checkOut: '04/21/18' 
      guests: 3 
      userId: 4
      locationId: 1  
    },
  },
  errors: {
    login: ['Incorrect username/password combination'],
    signup: ['Invalid username/password'],
    bookingForm: ['Invalid booking dates', 'select number of guests']
  },
  ui: {
    modal: null
  },
  session: {
    currentUser: {
      id: 1
      name: 'Aragorn'
      imgUrl: '/'
    }
  }
}
```