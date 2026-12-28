# TradeGate login redirect

Zerodha Kite Connect only accepts an HTTPS redirect URL. This GitHub Pages page is that URL: it
forwards Kite's login callback unchanged to the TradeGate backend on the home network
(`http://<mac-ip>:8000/api/v1/broker/zerodha/callback`). It contains no keys or code; the one-time
`request_token` can only be exchanged by the backend, which holds the API secret.

Kite redirect URL: `https://ranjitdhiman1990.github.io/tradegate-login/`
