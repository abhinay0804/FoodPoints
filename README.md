# FoodPoints

**FoodPoints** is a subscription-based food discovery and delivery platform that allows users to enjoy meals from a wide variety of restaurants and food vendors using redeemable food points. The platform leverages AI-powered recommendations to provide a personalized dining experience while managing subscriptions, ordering, and delivery seamlessly.

---

## Features

- **Subscription-Based Points System:** Prepay to earn food points and redeem meals throughout the year.  
- **AI-Powered Recommendations:** Personalized meal suggestions based on user preferences and order history.  
- **Wide Food Variety:** Access local favorites, trending snacks, desserts, and healthy meals.  
- **Seamless Ordering & Delivery Coordination:** Track orders and manage point redemption easily.  
- **Ratings & Feedback:** Users can review and rate meals to ensure quality and satisfaction.

---

## Tech Stack (Final MVP)

### Frontend
- ReactJS – web app for desktop users and admin dashboard  
- React Native – mobile app for iOS and Android  
- TailwindCSS / Material-UI – clean, responsive UI design  

### Backend
- Node.js with Express.js – scalable REST API server  
- Python (Flask/FastAPI) – for AI recommendation engine and data processing  

### Database
- PostgreSQL – relational database for users, vendors, subscriptions, points, and orders  
- Redis – caching for session management and faster AI query responses  

### AI / Recommendation Engine
- Python libraries: Pandas, NumPy, scikit-learn for personalization & food suggestions  
- Optional: TensorFlow / PyTorch for advanced recommendation models  

### Authentication & Security
- JWT (JSON Web Tokens) – secure authentication  
- bcrypt – password hashing  
- HTTPS + SSL Certificates – secure communication  

### Delivery & Points Management
- Custom Wallet System – track points, redemptions, and expiries  
- CRON Jobs / Background Workers – scheduled tasks for point expiry, notifications  

### Cloud & Deployment
- AWS / DigitalOcean / Render – hosting backend and AI services  
- S3 / Cloud Storage – store meal images, receipts, and vendor documents  
- Docker – containerized deployment for consistent environment  

### Analytics & Monitoring
- Google Analytics / Mixpanel – user behavior tracking  
- Sentry / LogRocket – error monitoring and debugging  

---

## How It Works

1. Users subscribe to a meal plan to earn redeemable food points.  
2. Browse a wide variety of meals from registered vendors.  
3. Redeem points to order meals anytime within the subscription period.  
4. AI engine suggests meals tailored to preferences and previous orders.  
5. Track orders and provide feedback to maintain quality.

---

## Objective

FoodPoints aims to make daily meals convenient, rewarding, and personalized. By connecting users with a network of vendors through a subscription model, it encourages loyalty, regular engagement, and an enhanced dining experience for both customers and vendors.

---

## License

[MIT License](LICENSE)
