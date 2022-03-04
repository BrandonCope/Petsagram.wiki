## Frontend route
	
### Landing page(only not logged in)
 - “/”
   - GET “/”
   - GET “/sign-up”

### Signup
 - “/sign-up”
   - GET “/sign-up”
   - GET “/login”

### Login
 - “/login”
   - GET “/login”
   - GET “/sign-up”

### Nav (Not logged in)
 - GET “/”

### Nav (Logged in)
 - GET “/”
 - GET “/profile/:user_id

### Home
 - “/”
   - GET “/”
   - GET “/profile/:user_id

### 404 Page
 - “/404-notfound”
   - GET “/404-notfound”
