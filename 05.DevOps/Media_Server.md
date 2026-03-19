#Programming #DevOps
How the flow works:

*1. Frontend user wants to upload → frontend calls your Django backend (e.g., GET /api/upload-token/)

*2. Django verifies the user is authenticated, then generates a token:

`import hmac, hashlib, time`

`ts = str(int(time.time()))`

`sig = hmac.new(SHARED_SECRET.encode(), ts.encode(), hashlib.sha256).hexdigest()`

`token = f"{ts}.{sig}"`

*3. Frontend uploads directly to media server: POST /upload?token=<token>

4. Media server verifies the HMAC signature and expiry — no API key, no direct DB call

5. Media server returns the image URL → frontend sends it to Django to store in DB






