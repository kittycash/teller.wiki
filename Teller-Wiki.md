# Endpoints
* **/api/reservation/reserve**
```
// Method: POST
// Accept: application/json
// URI: /api/reservation/reserve
// Args:
//    {"user_address": "<user_address>", "kitty_id": "<kitty_id>",\
 "coin_type": "<coin_type>", "verification_code": "<verification_code>"}

```

* **/api/reservation/getreservation**
```
// Method: GET
// Accept: application/json
// URI: /api/reservation/getreservation?status=
// Args:
//    status: Reservation status, available/reserved/all
```
* **/api/reservation/getdepositaddress**
```
// Method: GET
// Accept: application/json
// URI: /api/reservation/getdepositaddress?kittyid=?
// Args:
//    kittyID: kitty ID of required kitty box
```