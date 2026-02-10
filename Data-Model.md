Movie(movie_id, title, language, genre, duration)

Theatre(theatre_id, name, city, partner_id)
Screen(screen_id, theatre_id, capacity)

Show(show_id, movie_id, screen_id, show_time, show_date)

Seat(seat_id, screen_id, seat_type)
SeatInventory(show_id, seat_id, status)

Booking(booking_id, user_id, show_id, status, total_amount)
BookingSeat(booking_id, seat_id)
