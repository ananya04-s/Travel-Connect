✈️ TravelConnect
A modern, travel-themed Android application built in Kotlin that demonstrates Activity navigation using Intents — passing a user-entered message from a welcome screen to a destination screen, with smooth slide transitions and a Material Design 3 UI.

🎯 Project Overview
TravelConnect is a two-screen Android app designed to teach the fundamentals of Intent-based navigation:

ActivityOne (MainActivity) — a premium travel-themed welcome screen where the user enters their name or a short travel message.
ActivityTwo (SecondActivity) — a destination screen that receives the message via an Intent extra and displays it inside a beautifully styled card.

The app is intentionally simple and well-commented, making it ideal for learning Intents, ViewBinding, input validation, and Activity transitions while still looking like a polished, portfolio-ready product.

✨ Features

Splash Screen — branded sky-blue → teal gradient splash with the TravelConnect compass logo.
ActivityOne (Home/Welcome Screen)

Full-bleed scenic gradient background (sky blue → ocean teal) with a subtle mountains/sun/sea illustration.
App logo, title ("Welcome to TravelConnect"), and subtitle ("Your journey begins here ✈️").
Frosted "glass" card containing a rounded input field and a gradient "Start Journey →" button.
Footer quote: "Every destination begins with a single step."


Input Validation

Tapping "Start Journey" with an empty field shows a Toast: "Please enter your name before continuing."


Intent Navigation

On valid input, an Intent is created and the text is passed using the key "USER_MESSAGE".
A smooth slide + fade transition animates the move to ActivityTwo.


ActivityTwo (Destination Screen)

Sunset-gradient header with an airplane icon and a personalized greeting: "Hello, <name>! 🌍"
Subtitle: "Welcome to your next adventure."
The received message displayed inside a rounded, color-accented card.
A travel illustration (sun, sea, palm tree, cloud).
"← Back to Home" button that returns to ActivityOne with a reverse slide transition (also triggered by the system back gesture).


Animations

Button-press scale animation on both screens.
Slide-in/slide-out activity transitions in both directions.


Dark Mode — full Material 3 dark color scheme via values-night/colors.xml.
Responsive Layout — NestedScrollView + ConstraintLayout ensure the UI adapts to different screen sizes.


🛠️ Technologies Used

Language: Kotlin
IDE: Android Studio
UI: XML Layouts, Material Design 3, ViewBinding
Navigation: Explicit Intents with putExtra / getStringExtra
Animations: XML <set> animations (slide, fade, scale) + AndroidX SplashScreen API
Min SDK: 24 · Target/Compile SDK: 34


🖼 Screenshots

Add screenshots of the Splash Screen, ActivityOne (Home/Welcome), and ActivityTwo (Destination) here.

SplashHome (ActivityOne)Destination (ActivityTwo)screenshotscreenshotscreenshot

📂 Project Structure
app/src/main/java/com/example/travelconnect/
├── TravelConnectApp.kt          # Application class
└── ui/
    ├── SplashActivity.kt        # Branded splash screen
    ├── MainActivity.kt          # ActivityOne: welcome screen, input, Intent creation
    └── SecondActivity.kt        # ActivityTwo: receives Intent data, displays message

app/src/main/res/
├── layout/
│   ├── activity_splash.xml
│   ├── activity_main.xml        # ActivityOne layout
│   └── activity_second.xml      # ActivityTwo layout
├── drawable/                     # gradients, illustrations, icons
├── anim/                         # slide & button-press animations
├── values/ & values-night/       # colors, strings, themes (light/dark)
└── xml/                           # backup & data extraction rules

🔄 How Intents Work in This App
1. Creating and sending the Intent (ActivityOne → ActivityTwo)
In MainActivity.kt, when the "Start Journey →" button is tapped and the input is valid:
kotlinval intent = Intent(this, SecondActivity::class.java).apply {
    putExtra("USER_MESSAGE", userInput)
}
startActivity(intent)
overridePendingTransition(R.anim.slide_in_right, R.anim.slide_out_left)
2. Receiving the Intent data (ActivityTwo)
In SecondActivity.kt, the extra is retrieved safely with a null check:
kotlinval userMessage = intent.getStringExtra("USER_MESSAGE")

if (!userMessage.isNullOrBlank()) {
    tvGreeting.text = getString(R.string.greeting_format, userMessage)
    tvUserMessage.text = userMessage
} else {
    // Fallback text shown if no data was passed
}
3. Returning to ActivityOne
Tapping "← Back to Home" (or the system back gesture) calls finish() on SecondActivity, returning control to MainActivity with a reverse slide animation.

🚀 How to Run

Clone or extract this project into a folder.
Open the folder in Android Studio (Hedgehog / 2023.1.1 or newer recommended).
Let Gradle sync automatically (requires internet access on first run to download dependencies).
Connect a real device or start an emulator running Android 8.0 (API 24) or higher.
Click Run ▶.
On the welcome screen, type your name or a short message and tap "Start Journey →".
Confirm the destination screen shows your message, then tap "← Back to Home" to return.


🔮 Future Enhancements

Pass multiple values (name, destination, budget) using a Bundle or Parcelable data class.
Shared element transitions (e.g., animating the logo/airplane between screens).
Lottie-based travel animations (airplane flying, confetti on arrival).
Persist the last entered message using SharedPreferences or DataStore.
Add a third screen for trip itinerary details, extending the navigation graph.
Migrate to Jetpack Navigation Component / Compose Navigation.


