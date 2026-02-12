OUTPUT:  Terminal 


AUTHENTICATION FLOW TESTING OUTPUT


Below is the complete terminal output after successfully performing 
all four steps of the authentication process.



STEP 1: LOGIN


I sent a POST request to the /auth/login endpoint with my real email and password.

Command used:

Invoke-WebRequest -Method POST http://localhost:3000/auth/login `
-Headers @{"Content-Type"="application/json"} `
-Body '{"email":"mayankkappor54@gmail.com","password":"password123"}'

Response received:

StatusCode        : 200
StatusDescription : OK
Content           : {"message":"OTP sent","loginSessionId":"7jcry8"}

Server console output:

[OTP] Session 7jcry8 generated: 512267
POST /auth/login -> 200

The loginSessionId generated was: 7jcry8  
The OTP generated was: 512267



STEP 2: VERIFY OTP


Using the loginSessionId and OTP from Step 1, I verified the OTP.

Command used:

Invoke-WebRequest -Method POST http://localhost:3000/auth/verify-otp `
-Headers @{"Content-Type"="application/json"} `
-Body '{"loginSessionId":"7jcry8","otp":"512267"}' `
-WebSession $session

Response received:

StatusCode        : 200
StatusDescription : OK
Content           : {"message":"OTP verified","sessionId":"7jcry8"}

OTP verification was successful.



STEP 3: GENERATE JWT TOKEN


After OTP verification, I requested a JWT access token.

Command used:

$token = (Invoke-RestMethod -Method POST http://localhost:3000/auth/token `
-WebSession $session).access_token

Response received:

access_token : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im1heWFua2thcHBvcjU0QGdtYWlsLmNvbSIsInNlc3Npb25JZCI6IjcqY3J5OCIsImlhdCI6MTc3MDgzMzI2NCwiZXhwIjoxNzcwODM0MTY0fQ.xxxxxxxxxxxxxxxxxxxxxxxxxxxxx
expires_in   : 900

The JWT token was successfully generated.



STEP 4: ACCESS PROTECTED ROUTE


Finally, I accessed the protected route using the generated JWT token.

Command used:

Invoke-RestMethod -Method GET http://localhost:3000/protected `
-Headers @{"Authorization"="Bearer $token"}

Response received:

message        : Access granted
user           : {email=mayankkappor54@gmail.com; sessionId=7jcry8; iat=1770833264; exp=1770834164}
success_flag   : FLAG-bWF5YW5ra2FwcG9yNTR...

The protected route was accessed successfully, and the success_flag was generated.
