LOW LEVEL DESIGN (LLD):

1. Service-Level Design :

1.1 - Movie Catalog Service

1.2 Theatre & Show Service

Class Diagram (Textual)

Theatre
 ├── theatreId
 ├── name
 ├── city
 └── List<Screen>

Screen
 ├── screenId
 ├── capacity
 └── List<Seat>

Show
 ├── showId
 ├── movieId
 ├── screenId
 ├── showTime
 └── showDate

APIs
POST /theatres
POST /shows
PUT /shows/{id}
DELETE /shows/{id}

1.3 Seat Inventory Service (Critical LLD)

	Seat States
	AVAILABLE → LOCKED → BOOKED

1.4 Booking Service (Transactional LLD)

	Booking Flow (Code-Level)

1.5 Offer Engine (LLD)

1.6 Payment Service (LLD)

2. Database Design (LLD)

   Key Indexes

  (show_id, seat_id) → Seat Inventory

  (movie_id, city, date) → Show search

  (user_id, booking_id) → Booking history

3. Transaction Management (LLD)
   Approach

   DB transactions for booking & inventory

4. Error Handling & Idempotency

5. Performance Optimizations

6. Security (LLD)

