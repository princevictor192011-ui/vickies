VICKIES KITCHEN - 3 PAGE FRONTEND PROTOTYPE

FILES
- index.html      Home page and interactive menu
- checkout.html   Delivery details and order summary
- admin.html      Owner dashboard visual prototype
- styles.css      Shared responsive styling
- app.js          Menu, cart and page interactions

RUN
Open index.html with VS Code Live Server, or open it directly in a browser.
Keep all five files in the same folder.

IMPORTANT
This is a frontend prototype, not a production ordering/payment system.
- Cart is saved in browser localStorage.
- Checkout currently validates the phone number and previews totals only.
- No order is saved to a database.
- No Paystack payment is initiated or verified.
- Admin login is deliberately non-functional and has no credentials.
- Admin tables are visual examples, not live order data.

BEFORE REAL LAUNCH
1. Create a Supabase database and enable Row Level Security.
2. Implement server-side order creation and total calculation.
3. Create a Paystack transaction on the server.
4. Verify Paystack webhook signature, amount and NGN currency before marking paid.
5. Add secure admin authentication and admin-only policies.
6. Replace sample delivery areas, fees, menu and contact details with confirmed business information.
7. Use photos you own or have permission to use. The sample image URLs are remote and require internet access.

SAMPLE MENU PRICES AND DELIVERY FEES ARE PLACEHOLDERS.
