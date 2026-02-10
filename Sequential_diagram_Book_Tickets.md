Client
  |
  | POST /bookings
  v
Booking Service
  |
  |---> Redis (Seat Lock)
  |
  |---> Seat Inventory (Validate)
  |
  |---> Offer Engine
  |
  |---> Booking DB (Transaction)
  |
  |---> Seat Inventory (Update)
  |
  |---> Payment Service (Async)
  |
  v
Booking Confirmed
