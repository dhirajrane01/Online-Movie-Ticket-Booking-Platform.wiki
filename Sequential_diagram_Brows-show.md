Client
  |
  | GET /movies/{movieId}/shows?city&date
  v
API Gateway
  |
  v
Browse Service
  |
  |---> Show Repository (DB)
  |---> Seat Inventory Service
  |
  v
Response (Theatre, Show Time, Available Seats)
