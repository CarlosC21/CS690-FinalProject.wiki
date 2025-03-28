**Entities and Relationships**
1. User
* Attributes `userID`, `name`, `email`, `password`
* Relationships:
* * can create multiple itineraries
can track Budget and Bookings
2. Itnerary
* Attributes: `itineraryID`, `title`, `startDate`, `endDate`, `budget`
* Relationships:
* * Belongs to a User
* * Contains multiple Destinations
3. Destination
* Attributes: `destinationID`, `name`, `country`, `order`
* Relationships:
* * Belongs to an Itinerary
* * Contains multiple Activities
4. Activity
* Attributes: `activityID`. `name`, `type`, `cost` 
* Relationships:
* * Belongs to a Destination
5. Budget
* Attributes: `budgetID`, `totalAmount`, `remainingAmount`
* Relationships:
* * Belongs to an Itinerary
* * Tracks Expenses categorized as flights, hotels, food etc.
6. Booking 
* Attributes: `bookingID`, `type`, `cost`, `date`, `details`
* Relationships:
* * Belongs to an Itinerary
* * Linked to Budget for expense tracking
7. Sync System (Non-functional requirement)
* Ensures data synchronization across devices