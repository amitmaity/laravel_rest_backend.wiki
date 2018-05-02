Welcome to the laravel_rest_backend wiki!

The payload for register api:

`{"email":"amit@example.com","name":"Amit Maity","password":"123456","password_confirmation":"123456"}`


The payload for the login api:

`{"email":"amit@example.com","password":"123456"}`


The payload for the password reset mail api:

`{"email":"amit@example.com"}`


The payload for the password reset api:

`{"email":"amit@example.com","otp":"000000","password":"new_password"}`


All authenticated requests must have an extra header:

`Authorization: Bearer your_api_token`
