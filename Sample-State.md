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
        rooms: 
        beds: 
        bathroom:
        latitude: 
        longitude: 
        imageUrl:  
        userId: 8   
      }
    },
    reviews: {  
      id:  
      body:  
      userId:  
      locationId:  
    },
    bookings: {  
      id:  
      cost:  
      checkIn:  
      checkOut:  
      guests:  
      userId: 
      locationId:   
    },
  },
  errors: {
    login: ['Incorrect username/password combination'],
    signup: ['Invalid username/password'],
    bookingForm: ['Invalid booking dates', 'select number of guests']
  },
  session: {
    currentUser: {
      id: 1
      name: 'Aragorn'
      img_url: '/'
    }
  }
}
```