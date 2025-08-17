# Bungalow Booking Web Application Documentation

## 1. Overview
The **Bungalow Booking Web Application** provides an interactive interface for users to book bungalows, select dates, specify guest details, and calculate the total price before sending a booking request via email. The application integrates dynamic pricing, seasonal pricing rules, and validation mechanisms to ensure accurate calculations and seamless booking requests.

---
## 2. Key Functionalities

### 2.1 Bungalow Selection
- Users can select one or multiple bungalows for their stay.
- Available bungalows:
  - **Casa Cedar (Bungalow 1)**
  - **Casa Amendoeira (Bungalow 2)**
  - **Casa Petra (Bungalow 3)**
- Selection uses a multi-select dropdown with helper text explaining how to select multiple options.
- Dynamic updates ensure that guest fields are only displayed for selected bungalows.

### 2.2 Date Selection
- **Check-in Date:** Users must select a valid check-in date.
- **Check-out Date:** Users must select a check-out date after the check-in date.
- Both fields enforce a minimum date equal to the current date to prevent past bookings.
- Error handling ensures valid input before proceeding.

### 2.3 Guest Details
- Users specify the number of guests per selected bungalow.
- Limits per bungalow:
  - **Casa Cedar (Bungalow 1):** 1-4 guests
  - **Casa Amendoeira (Bungalow 2):** 1-4 guests
  - **Casa Petra (Bungalow 3):** 1-6 guests
- Error handling prevents input of guest numbers beyond limits.
- Additional guest fees apply based on guest count beyond standard occupancy.

### 2.4 Dynamic Pricing System
- The pricing is calculated based on the stay period.
- Prices are stored in pre-defined seasonal pricing periods:
  - **Casa Cedar & Casa Amendoeira Pricing:** Ranges from **€90** to **€110** per night based on the season.
  - **Casa Petra Pricing:** Ranges from **€130** to **€399** per night depending on the date range.
- Additional charges:
  - Cleaning Fee: **€100 per bungalow**.
  - Additional guest fees:
    - **Bungalows 1 & 2:** €10 per extra guest per night beyond 2 guests.
    - **Bungalow 3:** €20 per extra guest per night beyond 2 guests.
- The application dynamically calculates the price for each night based on the date range and applies the correct rate.

### 2.5 Price Calculation
- The user clicks the **"Calculate Price"** button to compute the total cost.
- The following details are displayed:
  - Number of nights.
  - Average nightly rate (entire stay).
  - Price per guest (entire stay).
  - Average nightly rate per guest.
  - Cleaning fee.
  - Additional guest fee.
  - **Total price** of the stay.
- The price calculation dynamically updates based on user inputs.
- If a valid booking is created, the **"Send Booking Request"** button is displayed.

### 2.6 Booking Request (Email Integration)
- Users can submit a booking request via email after calculating the price.
- Clicking **"Send Booking Request"** generates an email with the following details:
  - User Name
  - Email Address
  - Selected Bungalows
  - Check-in & Check-out dates
  - Number of guests per bungalow
  - Price breakdown
  - Additional comments
- The email is sent to **info@gomadeira.co**.

---
## 3. Validation & Error Handling
- The system ensures all required fields are filled before proceeding.
- Common validation checks:
  - Name and email must be provided.
  - A valid email format is enforced.
  - At least one bungalow must be selected.
  - Dates must be valid (Check-out cannot be before Check-in).
  - Guest counts must be within the allowed limits.
- Error messages appear when invalid input is detected and automatically disappear after **5 seconds**.

---
## 4. UI & UX Features
- **Responsive design** ensures usability across desktop and mobile devices.
- **Intuitive form layout** with clearly labeled input fields.
- **Hover effects and animations** improve user experience.
- **Dynamic content updates** prevent unnecessary form submissions and improve real-time feedback.
- **Price breakdown table** offers transparent cost calculations.

---
## 5. Future Enhancements (Potential Features)
- **Online payment integration** to allow direct bookings with payment processing.
- **Availability checking system** to prevent overbooking.
- **Multi-language support** to cater to international users.
- **User account system** for managing past and future bookings.
- **Admin panel** for booking management and dynamic price adjustments.

---
## 6. Summary
The **Bungalow Booking Web Application** provides an efficient, user-friendly interface for reserving bungalows in Madeira. It features dynamic pricing, real-time price calculations, email booking requests, and robust input validation. Future enhancements could further streamline the booking process and improve customer experience.


