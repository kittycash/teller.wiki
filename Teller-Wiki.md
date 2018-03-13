# Endpoints
* **/api/reservation/reserve**

  > Args: {"user_address": "<user_address>", "kitty_id": "<kitty_id>", "coin_type": "<coin_type>", "verification_code": "<verification_code>"}
* **/api/reservation/cancel**

  > Args: {"user_address": "<user_address>", "kitty_id": "<kitty_id>"}
* **/api/reservation/getreservation**

  > Args: {"status": "Reservation status, available/reserved/all"}
* **/api/reservation/getdepositaddress**
  > Args: {"user_address": "<user_address>", "kitty_id": "<kitty_id>"}