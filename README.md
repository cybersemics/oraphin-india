# oraphin-india

Landing page for Oraphin's offer to customers in India: en-IN copy, prices in rupees inclusive of
GST, and Paddle checkout (merchant of record) with UPI. Static HTML, no build step, served by GitHub
Pages.

Checkout goes live once the Paddle account is approved: fill in `PADDLE.clientToken` and the two
price IDs at the bottom of `index.html` (INR prices, UPI enabled under Checkout > Checkout
configuration > Payment methods). Until then the buttons show an order-by-email note.
