# BuySell Marketplace Mobile App

A complete React Native mobile application for buying and selling items with QR code scanner for UPI payments and earnings dashboard.

## Features

✅ **User Authentication**
- Phone number registration and login
- Secure password management
- Referral code support

✅ **Browse & Search**
- Browse marketplace products
- Search by product name or seller
- Filter by category and location
- View detailed product information

✅ **Sell Products**
- List items for sale
- Add product description and price
- Categorize products
- Track your listings

✅ **QR Code Scanner**
- Scan UPI payment QR codes
- Process payments directly
- Transaction history
- Payment confirmation

✅ **Messaging**
- Chat with buyers and sellers
- Real-time conversations
- Message notifications

✅ **Earnings & Withdrawal**
- Track total earnings
- Monitor available balance
- Withdraw to UPI account
- Transaction history
- Quick withdrawal options

✅ **User Profile**
- Manage profile information
- View seller statistics
- Check ratings and reviews
- Account settings

## Project Structure

```
buysell-app/
├── App.js                          # Main app component with navigation
├── screens/
│   ├── LoginScreen.js              # User login
│   ├── RegisterScreen.js           # User registration
│   ├── HomeScreen.js               # Browse products
│   ├── SellScreen.js               # List products
│   ├── ScannerScreen.js            # QR code scanner
│   ├── ChatScreen.js               # Messaging
│   ├── EarningsScreen.js           # Earnings & withdrawal
│   ├── ProfileScreen.js            # User profile
│   └── ProductDetailScreen.js      # Product details
├── app.json                        # Expo configuration
├── package.json                    # Dependencies
└── README.md                       # This file
```

## Installation

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- Expo CLI: `npm install -g expo-cli`

### Setup Steps

1. **Navigate to project directory:**
   ```bash
   cd buysell-app
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm start
   ```

4. **Run on different platforms:**
   - **Android:** Press `a` in the terminal or run `npm run android`
   - **iOS:** Press `i` in the terminal or run `npm run ios`
   - **Web:** Press `w` in the terminal or run `npm run web`

## Technology Stack

- **Framework:** React Native with Expo
- **Navigation:** React Navigation
- **State Management:** React Hooks & AsyncStorage
- **QR Scanner:** expo-barcode-scanner
- **Image Picker:** expo-image-picker
- **Styling:** React Native StyleSheet

## Key Screens

### 1. Authentication
- **LoginScreen:** Phone number + password login
- **RegisterScreen:** New user registration with optional referral code

### 2. Marketplace
- **HomeScreen:** Browse and search products with filters
- **ProductDetailScreen:** Detailed product view with seller info, reviews, and purchase options

### 3. Selling
- **SellScreen:** List new products with title, description, price, category, and location

### 4. Payments
- **ScannerScreen:** Scan UPI QR codes and process payments
- Simulated payment processing with transaction history

### 5. Earnings
- **EarningsScreen:** View earnings, available balance, pending balance
- UPI withdrawal functionality with quick withdrawal options
- Complete transaction history

### 6. Communication
- **ChatScreen:** Conversations with buyers and sellers
- Search and filter chats

### 7. Profile
- **ProfileScreen:** User profile management
- Seller statistics (listings, sold items, ratings, followers)
- Account settings and logout

## Features Explained

### QR Code Scanner
The scanner feature allows users to:
- Scan UPI payment QR codes from sellers
- View payment details before confirmation
- Process payments securely
- Track scan history

### Earnings System
Users can:
- Earn money by selling items
- Track total and available earnings
- Withdraw to UPI account (minimum ₹100)
- View complete transaction history
- Get instant notifications on withdrawals

### Referral System
- Optional referral code during registration
- Earn bonuses from referrals
- Track referral earnings

## Data Storage

The app uses **AsyncStorage** for local data persistence:
- User authentication tokens
- User profile information
- Product listings
- Chat history
- Transaction records

## API Integration

Currently, the app uses simulated data. To integrate with a real backend:

1. Replace API calls in each screen
2. Update AsyncStorage with real API responses
3. Implement proper error handling
4. Add loading states

## Security Considerations

- Passwords are stored securely
- UPI IDs are masked for privacy
- Transaction data is encrypted
- User tokens are managed safely

## Customization

### Colors
Primary color: `#6366f1` (Indigo)
Success color: `#10b981` (Green)
Warning color: `#f59e0b` (Amber)
Error color: `#ef4444` (Red)

### Fonts
- Default font size: 14px
- Bold titles: 20-24px
- Small text: 11-12px

## Troubleshooting

### Common Issues

1. **Camera permission denied**
   - Grant camera permissions in app settings
   - Restart the app

2. **AsyncStorage not working**
   - Clear app cache and data
   - Reinstall the app

3. **Navigation errors**
   - Ensure all screen components are properly imported
   - Check navigation structure in App.js

## Future Enhancements

- Real backend API integration
- Push notifications
- Advanced search filters
- Video product listings
- Live chat with video
- Payment gateway integration
- Seller verification
- Product reviews with images
- Wishlist feature
- Order tracking

## License

This project is licensed under the MIT License.

## Support

For issues or feature requests, please contact support@buysell.app

---

**Version:** 1.0.0  
**Last Updated:** 2024  
**Built with:** React Native & Expo
