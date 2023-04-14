```javascript
{
  entities: {
    restaurants: {
      1: {
        id: 1,
        urlId: 'the-cheesecake-factory-san-francisco-san-francisco-8',
        name: 'The Cheesecake Factory',
        bio: 'The Cheesecake Factory offers something for everyone featuring a wide variety of over 200 menu items prepared fresh to order each day, plus over 30 legendary varieties of the Finest Cheesecake.',
        address: '251 Geary St, San Francisco, CA 94102',
        phoneNumber: '(415) 391-4444',
        priceRange: 2,
        neighborhood: 'Downtown',
        cuisine: 'American (Traditional)',
        ownerId: 1
      }
    },
    reservations: {
      1: {
        id: 1,
        date: '4/16/2023',
        time: '1:00 PM',
        spacesReserved: 4,
        dinerId: 2,
        restaurantId: 1
      }
    },
    reviews: {
      1: {
        id: 1,
        overall: 4,
        food: 3,
        service: 4,
        ambience: 4,
        review: 'Food was delicious!'
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ['Incorrect username/password combination'],
    restaurantForm: ['Restaurant "Bio" field cannot be blank'],
    reservationForm: ['Reservation "First Name" field cannot be blank'],
    reviewForm: ['Review "Ambience" rating cannot be blank'],
    profileForm: ['Profile "Primary Neighborhood" field cannot be blank'],
  },
  session: { currentUserId: 2 }
}
```