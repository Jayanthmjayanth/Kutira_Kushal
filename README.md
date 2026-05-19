Kutira-Kushala
Overview
Kutira-Kushala is an Android marketplace application developed to connect cottage-industry producers with wholesale buyers. The platform enables small-scale producers to showcase their products, manage business details, and receive customer inquiries, while buyers can easily discover businesses, browse products, and contact sellers.
The application is built using Kotlin and Android Jetpack Compose with Firebase services for authentication, storage, and real-time database management.
________________________________________
Features
Authentication & User Roles
•	Google Sign-In authentication using Firebase Authentication.
•	Separate user roles:
o	Producer
o	Buyer
•	Role-based navigation and dashboard access.
Producer Features
•	Create and manage business profile.
•	Upload business logo and product images.
•	Add, edit, and delete products.
•	Mention:
o	Product name
o	Category
o	Price
o	Quantity
o	Production capacity
o	Description
•	Update business availability and accepting-order status.
•	AI-assisted product description/tagline helper.
Buyer Features
•	Browse all listed businesses.
•	Filter businesses by category.
•	View product details and producer information.
•	Contact producers using:
o	Phone call
o	WhatsApp
•	View producer capacity and available products.
Firebase Integration
•	Firebase Authentication
•	Cloud Firestore
•	Firebase Storage
•	Firestore security rules
•	Firebase indexing support
________________________________________
Technology Stack
Technology	Purpose
Kotlin	Main programming language
Jetpack Compose	UI development
Material 3	UI design system
Firebase Authentication	User authentication
Cloud Firestore	Database
Firebase Storage	Image storage
Navigation Compose	Screen navigation
Coil	Image loading
Kotlin Coroutines & Flow	Asynchronous operations
Gradle Kotlin DSL	Build configuration
________________________________________
Project Structure
Kutira_Kushala/
│
├── app/
│   ├── src/main/java/com/example/kutira_kushala/
│   │   ├── data/
│   │   │   ├── genai/
│   │   │   ├── model/
│   │   │   ├── repo/
│   │   │   ├── DemoCatalog.kt
│   │   │   ├── DirectoryFilter.kt
│   │   │   └── ImageCompressor.kt
│   │   │
│   │   ├── navigation/
│   │   ├── ui/
│   │   │   ├── screens/
│   │   │   ├── theme/
│   │   │   └── viewmodel/
│   │   │
│   │   ├── KutiraApp.kt
│   │   └── MainActivity.kt
│   │
│   ├── google-services.json
│   └── build.gradle.kts
│
├── firestore.rules
├── firestore.indexes.json
├── storage.rules
├── firebase.json
├── build.gradle.kts
└── settings.gradle.kts
________________________________________
Requirements
Before running the project, ensure the following are installed:
•	Android Studio
•	JDK 11 or later
•	Android SDK (Compile SDK 36)
•	Firebase Project
•	Google Services JSON configuration file
________________________________________
Firebase Configuration
Step 1: Create Firebase Project
1.	Open Firebase Console.
2.	Create a new Firebase project.
3.	Add an Android app.
4.	Download the google-services.json file.
5.	Place it inside:
app/google-services.json
Step 2: Enable Firebase Services
Enable the following Firebase products:
•	Firebase Authentication
•	Cloud Firestore
•	Firebase Storage
Step 3: Authentication Setup
Enable Google Sign-In from:
Firebase Console → Authentication → Sign-in Method
________________________________________
Firestore Database Structure
users/{userId}
businesses/{businessId}
businesses/{businessId}/products/{productId}
Storage Structure
businesses/{businessId}/...
________________________________________
Installation & Setup
Clone Repository
git clone <repository-url>
Open in Android Studio
1.	Open Android Studio.
2.	Select “Open Existing Project”.
3.	Choose the project folder.
Sync Gradle
Allow Gradle to download dependencies.
Run Application
1.	Connect an Android device or start an emulator.
2.	Click Run.
________________________________________
Build Commands
Build Debug APK
./gradlew assembleDebug
Build Release APK
./gradlew assembleRelease
Run Unit Tests
./gradlew test
Run Instrumentation Tests
./gradlew connectedAndroidTest
Windows PowerShell
.\gradlew.bat assembleDebug
________________________________________
Main Screens
Screen	Description
BootstrapScreen	Determines app start route
SignInScreen	Handles Google login
RoleSelectScreen	Select user role
ProducerHomeScreen	Producer dashboard
ProfileEditorScreen	Edit business profile
ProductEditorScreen	Manage products
BuyerDirectoryScreen	Browse businesses
BusinessDetailScreen	View business details
________________________________________
Security Rules
Firestore Rules
•	User data accessible only to authenticated owners.
•	Public access allowed for businesses and products.
Storage Rules
•	Only authenticated owners can upload images.
•	Image size limit: 5 MB.
•	Restricted file types for uploads.
________________________________________
Future Enhancements
•	Online payment integration
•	Real-time chat support
•	Order tracking system
•	Admin dashboard
•	Multi-language support
•	Push notifications
•	Advanced analytics
•	Gemini AI integration
________________________________________
Advantages of the System
•	Supports small-scale cottage industries.
•	Provides digital visibility to producers.
•	Simplifies buyer-seller communication.
•	Easy-to-use modern Android interface.
•	Secure Firebase backend.
________________________________________
Author
Developed by Jayanth M.
________________________________________
License
This project is intended for educational and academic purposes.
