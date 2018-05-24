# Welcome to the laravel_rest_backend wiki!

The payload for register api(/api/register):

`{"email":"amit@example.com","name":"Amit Maity","password":"123456","password_confirmation":"123456"}`


The payload for the login api(/api/login):

`{"email":"amit@example.com","password":"123456"}`


The payload for the password reset mail api(/api/send-password-reset-mail):

`{"email":"amit@example.com"}`


The payload for the password reset api(/api/reset-password):

`{"email":"amit@example.com","otp":"000000","password":"new_password"}`


All authenticated requests must have an extra header:

`Authorization: Bearer your_api_token`

The payload for the password change api(/api/change-password):

`{"oldpassword":"your old password","newpassword":"your new password"}`


### Notes:
* Calling the /api/logout endpoint will invalidate the current token, i.e. log you out from all devices. Call logout api only when such requirement required, else simply remove the user details from your frontend app.
* Call the /api/user at app initialisation with the auth token to check if the token is still valid. If you get unauthorised response then you have to redirect user to the login page in your frontend app.