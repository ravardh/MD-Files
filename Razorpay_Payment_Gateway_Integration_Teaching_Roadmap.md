# Razorpay Payment Gateway Integration - Teaching Roadmap

## Overview
This guide will help you integrate Razorpay Payment Gateway in a MERN stack application (Test Mode).

---

## Prerequisites
1. Razorpay Test Account (Sign up at https://razorpay.com)
2. Test API Keys from Razorpay Dashboard → Settings → API Keys
3. Add keys to your `.env` file in the server folder:
   ```
   RAZORPAY_TEST_API_KEY=rzp_test_xxxxxxxxxxxx
   RAZORPAY_TEST_API_SECRET=xxxxxxxxxxxxxxxxxxxxxxxx
   ```

---

## Step-by-Step Implementation

### STEP 1: Install Razorpay Package (Backend)

```bash
cd server
npm install razorpay
```

**Explain:** This installs the official Razorpay Node.js SDK.

---

### STEP 2: Create Razorpay Config File (Backend)

**File:** `server/src/config/razorpay.js`

```javascript
import Razorpay from "razorpay";

// Initialize Razorpay instance with your credentials
const razorpay = new Razorpay({
  key_id: process.env.RAZORPAY_TEST_API_KEY,
  key_secret: process.env.RAZORPAY_TEST_API_SECRET,
});

// Function to verify Razorpay connection
export const verifyRazorpayConnection = async () => {
  const orders = await razorpay.orders.all({ count: 1 });
  return orders;
};

export default razorpay;
```

**Explain:**
- We import the Razorpay package
- Create a new instance with our API keys from environment variables
- Add a verify function to check if credentials are working
- Export both the instance and verify function

---

### STEP 3: Create Payment Controller (Backend)

**File:** `server/src/controllers/paymentController.js`

```javascript
import razorpay from "../config/razorpay.js";
import crypto from "crypto";

// Step 1: Create Razorpay Order
export const createOrder = async (req, res, next) => {
  try {
    const { amount } = req.body;

    // Validate amount
    if (!amount) {
      const error = new Error("Amount is required");
      error.statusCode = 400;
      return next(error);
    }

    // Razorpay expects amount in paise (1 INR = 100 paise)
    const options = {
      amount: Math.round(amount * 100),
      currency: "INR",
      receipt: `receipt_${Date.now()}`,
    };

    // Create order using Razorpay
    const order = await razorpay.orders.create(options);

    console.log("Razorpay Order Created:", order);

    res.status(200).json({
      success: true,
      message: "Order created successfully",
      order,
    });
  } catch (error) {
    console.error("Razorpay Order Error:", error);
    next(error);
  }
};

// Step 2: Verify Payment Signature
export const verifyPayment = async (req, res, next) => {
  try {
    const { razorpay_order_id, razorpay_payment_id, razorpay_signature } =
      req.body;

    // Validate required fields
    if (!razorpay_order_id || !razorpay_payment_id || !razorpay_signature) {
      const error = new Error("All payment details are required");
      error.statusCode = 400;
      return next(error);
    }

    // Create signature to verify
    const body = razorpay_order_id + "|" + razorpay_payment_id;

    const expectedSignature = crypto
      .createHmac("sha256", process.env.RAZORPAY_TEST_API_SECRET)
      .update(body.toString())
      .digest("hex");

    // Compare signatures
    const isAuthentic = expectedSignature === razorpay_signature;

    if (isAuthentic) {
      console.log("Payment Verified Successfully");
      res.status(200).json({
        success: true,
        message: "Payment verified successfully",
        paymentId: razorpay_payment_id,
      });
    } else {
      console.log("Payment Verification Failed");
      res.status(400).json({
        success: false,
        message: "Payment verification failed",
      });
    }
  } catch (error) {
    console.error("Payment Verification Error:", error);
    next(error);
  }
};

// Get Razorpay Key (for frontend)
export const getKey = async (req, res, next) => {
  try {
    res.status(200).json({
      success: true,
      key: process.env.RAZORPAY_TEST_API_KEY,
    });
  } catch (error) {
    next(error);
  }
};
```

**Explain:**
- **createOrder:** Creates a payment order with Razorpay (amount in paise)
- **verifyPayment:** Verifies the payment signature using HMAC SHA256
- **getKey:** Returns the Razorpay Key ID to frontend (safe to expose)

**Key Concepts:**
- Amount is in paise (₹100 = 10000 paise)
- Signature verification prevents tampering
- We use crypto module (built-in Node.js) for HMAC

---

### STEP 4: Create Payment Routes (Backend)

**File:** `server/src/routers/paymentRouter.js`

```javascript
import express from "express";
import {
  createOrder,
  verifyPayment,
  getKey,
} from "../controllers/paymentController.js";
import { Protect } from "../middlewares/authMiddleware.js";

const router = express.Router();

// Get Razorpay Key ID (protected)
router.get("/getkey", Protect, getKey);

// Create Razorpay Order (protected)
router.post("/create-order", Protect, createOrder);

// Verify Payment (protected)
router.post("/verify", Protect, verifyPayment);

export default router;
```

**Explain:**
- All routes are protected (user must be logged in)
- Three endpoints: getkey, create-order, verify

---

### STEP 5: Update index.js to Include Payment Routes (Backend)

**File:** `server/index.js`

Add imports at the top:
```javascript
import PaymentRouter from "./src/routers/paymentRouter.js";
import { verifyRazorpayConnection } from "./src/config/razorpay.js";
```

Add route middleware:
```javascript
app.use("/payment", PaymentRouter);
```

Add Razorpay connection check in `app.listen()` callback (after Cloudinary check):
```javascript
try {
  await verifyRazorpayConnection();
  console.log("Razorpay API is Working ✓");
} catch (error) {
  console.error("Error Connecting Razorpay API :", error.message);
}
```

**Explain:** 
- Registers the payment routes under `/payment` prefix
- Verifies Razorpay connection on server startup (like Cloudinary)

---

### STEP 6: Update Order Model (Optional - Backend)

**File:** `server/src/models/orderModel.js`

Add these fields inside `orderValue`:
```javascript
razorpay_order_id: {
  type: String,
},
razorpay_payment_id: {
  type: String,
},
```

**Explain:** Stores payment details for order tracking and refunds.

---

### STEP 7: Add Razorpay Script to HTML (Frontend)

**File:** `client/index.html`

Add inside `<head>`:
```html
<script src="https://checkout.razorpay.com/v1/checkout.js"></script>
```

**Explain:** Loads Razorpay's checkout widget script.

---

### STEP 8: Update CheckoutPage (Frontend)

**File:** `client/src/pages/CheckoutPage.jsx`

#### 8.1 Update Payment Method State
```javascript
const [paymentMethod, setPaymentMethod] = useState("razorpay");
```

#### 8.2 Update Payment Method Options
```javascript
{[
  { id: "razorpay", label: "💳 Pay Online (Card/UPI/Wallet)" },
  { id: "cod", label: "🏠 Cash on Delivery" },
].map((method) => (
```

#### 8.3 Create Razorpay Payment Handler Function
```javascript
const handleRazorpayPayment = async () => {
  try {
    const { total } = calculatePrices();

    // Step 1: Get Razorpay Key
    const keyResponse = await api.get("/payment/getkey");
    const { key } = keyResponse.data;

    // Step 2: Create Order on Backend
    const orderResponse = await api.post("/payment/create-order", {
      amount: total,
    });
    const { order } = orderResponse.data;

    // Step 3: Open Razorpay Checkout
    const options = {
      key: key,
      amount: order.amount,
      currency: order.currency,
      name: "Cravings",
      description: "Food Order Payment",
      order_id: order.id,
      handler: async function (response) {
        // Step 4: Verify Payment
        try {
          const verifyResponse = await api.post("/payment/verify", {
            razorpay_order_id: response.razorpay_order_id,
            razorpay_payment_id: response.razorpay_payment_id,
            razorpay_signature: response.razorpay_signature,
          });

          if (verifyResponse.data.success) {
            toast.success("Payment successful!");

            // Step 5: Place Order
            await placeOrderAfterPayment({
              paymentStatus: "paid",
              razorpay_order_id: response.razorpay_order_id,
              razorpay_payment_id: response.razorpay_payment_id,
            });
          }
        } catch (error) {
          console.error("Payment verification failed:", error);
          toast.error("Payment verification failed");
        }
      },
      prefill: {
        name: user.fullName,
        email: user.email,
        contact: user.mobileNumber,
      },
      theme: {
        color: "#f97316",
      },
    };

    const razorpay = new window.Razorpay(options);
    razorpay.open();

    // Handle payment failure
    razorpay.on("payment.failed", function (response) {
      console.error("Payment failed:", response.error);
      toast.error("Payment failed. Please try again.");
    });
  } catch (error) {
    console.error("Razorpay error:", error);
    toast.error("Failed to initiate payment");
  }
};
```

#### 8.4 Update handlePlaceOrder Function
```javascript
const handlePlaceOrder = async () => {
  if (!user || !cart) {
    toast.error("Session expired. Please login again.");
    navigate("/login");
    return;
  }

  setIsProcessing(true);

  try {
    if (paymentMethod === "cod") {
      await handleCODPayment();
    } else {
      await handleRazorpayPayment();
    }
  } catch (error) {
    console.error("Order error:", error);
    toast.error("Something went wrong");
  } finally {
    setIsProcessing(false);
  }
};
```

---

## Payment Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    RAZORPAY PAYMENT FLOW                        │
└─────────────────────────────────────────────────────────────────┘

User clicks "Place Order"
         │
         ▼
┌─────────────────┐
│ Frontend calls  │
│ GET /getkey     │──────► Returns RAZORPAY_KEY_ID
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ Frontend calls  │
│ POST /create-   │──────► Returns order object with order.id
│ order           │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ Razorpay        │
│ Checkout Opens  │──────► User pays (Card/UPI/Wallet)
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ On Success:     │
│ handler()       │──────► Receives razorpay_order_id,
│ callback        │        razorpay_payment_id, razorpay_signature
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ Frontend calls  │
│ POST /verify    │──────► Backend verifies signature
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ If verified:    │
│ Place Order     │──────► Save order to database
└─────────────────┘
```

---

## Test Card Details (For Testing)

| Card Network | Card Number      | Expiry | CVV |
|-------------|------------------|--------|-----|
| Mastercard  | 5267 3181 8797 5449 | Any future date | Any 3 digits |
| Visa        | 4111 1111 1111 1111 | Any future date | Any 3 digits |

**UPI Test ID:** success@razorpay (for successful payment)

---

## Common Errors & Solutions

| Error | Cause | Solution |
|-------|-------|----------|
| "Invalid API Key" | Wrong key in .env | Check RAZORPAY_TEST_API_KEY |
| "Signature mismatch" | Wrong secret or corrupted data | Check RAZORPAY_TEST_API_SECRET |
| "Order creation failed" | Amount is 0 or invalid | Ensure amount > 0 |
| "Error Connecting Razorpay API" | Invalid credentials | Verify both keys in .env |

---

## Files Created/Modified Summary

### New Files (Backend):
1. `server/src/config/razorpay.js` - Razorpay configuration
2. `server/src/controllers/paymentController.js` - Payment logic
3. `server/src/routers/paymentRouter.js` - Payment routes

### Modified Files:
1. `server/index.js` - Added payment router
2. `server/src/models/orderModel.js` - Added payment fields
3. `client/index.html` - Added Razorpay script
4. `client/src/pages/CheckoutPage.jsx` - Payment integration

---

## Quick Recap for Students

1. **Backend Setup:**
   - Install razorpay: `npm install razorpay`
   - Create config → controller → routes
   - Add routes to index.js

2. **Frontend Setup:**
   - Add Razorpay script to index.html
   - Call APIs in sequence: getkey → create-order → verify
   - Use `window.Razorpay` to open checkout

3. **Key Points:**
   - Amount in paise (×100)
   - Never expose KEY_SECRET to frontend
   - Always verify signature on backend
   - Test mode uses test credentials
   - Server startup shows "Razorpay API is Working ✓" if connected

---

## Homework/Practice

1. Add a "Retry Payment" button for failed payments
2. Show payment receipt after successful payment
3. Implement refund functionality using Razorpay's refund API

---

**Happy Coding! 🚀**
