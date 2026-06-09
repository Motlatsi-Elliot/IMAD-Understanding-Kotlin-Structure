# 📱 Introduction to Mobile App Development — Kotlin (Android)
Here's everything you need to know for your practicum. I'll cover structure, code explanations, and where things go.

## 🗂️ 1. Project Structure
When you create an Android project in Android Studio, here's what matters:
app/
 ├── manifests/
 │    └── AndroidManifest.xml       ← Declares app name, activities, permissions
 ├── java/com.example.myapp/
 │    └── MainActivity.kt           ← Your main code lives here
 └── res/
      ├── layout/
      │    └── activity_main.xml    ← Your UI (buttons, text, etc.)
      ├── values/
      │    ├── strings.xml          ← Text content
      │    └── colors.xml           ← Color definitions
      └── drawable/                 ← Images/icons

##🏠 2. MainActivity.kt — The Heart of Your App
kotlinpackage com.example.myapp          // Your app's unique namespace

import android.os.Bundle            // Needed for onCreate
import androidx.appcompat.app.AppCompatActivity  // Base class for activities
import android.widget.Button        // Import UI components you use
import android.widget.TextView

class MainActivity : AppCompatActivity() {  // Your activity inherits AppCompatActivity

    // Called when the app first launches
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)           // Always call this first
        setContentView(R.layout.activity_main)       // Links to activity_main.xml
    }
}
What each line does:
LinePurposepackageUnique ID for your appimportBrings in classes you'll useclass MainActivity : AppCompatActivity()Declares your screen/activityoverride fun onCreate(...)Runs when screen openssuper.onCreate(...)Initializes Android internals — never skip thissetContentView(R.layout.activity_main)Connects Kotlin code to the XML layout

## 🎨 3. activity_main.xml — Building the UI
xml<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:id="@+id/tvMessage"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World!"
        android:textSize="20sp" />

    <Button
        android:id="@+id/btnClick"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Click Me" />

</LinearLayout>
Key attributes explained:
AttributeMeaningandroid:id="@+id/tvMessage"Gives the view a name so Kotlin can find itmatch_parentFills the full width/height of the parentwrap_contentOnly as big as its contentandroid:textThe text showndpDensity-independent pixels — use for sizes/marginsspScale-independent pixels — use for text size only

## 🔗 4. Connecting XML to Kotlin (findViewById)
kotlinoverride fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)

    // Find views by their XML id
    val tvMessage = findViewById<TextView>(R.id.tvMessage)
    val btnClick = findViewById<Button>(R.id.btnClick)

    // Set a click listener on the button
    btnClick.setOnClickListener {
        tvMessage.text = "Button was clicked!"   // Change the text
    }
}
Key concepts:

findViewById<Type>(R.id.yourId) — finds the view from XML
setOnClickListener { } — runs the code inside { } when tapped
R.id. — always references IDs from your XML


## 📦 5. Variables and Data Types
kotlinval name = "John"          // val = constant (can't change)
var age = 20               // var = variable (can change)
var score: Int = 0         // Explicit type
var price: Double = 9.99
var isLoggedIn: Boolean = false
var letter: Char = 'A'

## 🔁 6. Control Flow
kotlin// If / else
if (age >= 18) {
    println("Adult")
} else {
    println("Minor")
}

// When (like switch)
when (score) {
    100 -> println("Perfect!")
    in 70..99 -> println("Good")
    else -> println("Keep trying")
}

// For loop
for (i in 1..5) {
    println(i)    // prints 1, 2, 3, 4, 5
}

// While loop
var count = 0
while (count < 3) {
    count++
}

## 📋 7. Functions
kotlin// Define a function
fun greet(name: String): String {
    return "Hello, $name!"
}

// Call it
val message = greet("John")

// Function with no return value
fun showToast(message: String) {
    Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
}
$name inside a string is string interpolation — it inserts the variable's value.

## 🔔 8. Toast Messages (Quick Popups)
kotlinToast.makeText(this, "Hello!", Toast.LENGTH_SHORT).show()
ParameterOptionsthisThe current activity context"Hello!"Message to displayToast.LENGTH_SHORTShort display / Toast.LENGTH_LONG for longer

## 📝 9. EditText — Getting User Input
In XML:
xml<EditText
    android:id="@+id/etName"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:hint="Enter your name"
    android:inputType="text" />
In Kotlin:
kotlinval etName = findViewById<EditText>(R.id.etName)

btnClick.setOnClickListener {
    val userInput = etName.text.toString()   // .toString() is important!
    tvMessage.text = "Hello, $userInput"
}

## 🗺️ 10. AndroidManifest.xml — Declaring Your App
xml<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Permissions go here (above <application>) -->
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:label="My App"
        android:icon="@mipmap/ic_launcher">

        <!-- Every Activity must be declared here -->
        <activity android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <!-- This marks MainActivity as the LAUNCHER (first screen) -->
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

    </application>
</manifest>

##  📱 11. Multiple Screens (Intents)
kotlin// Navigate from MainActivity to SecondActivity
val intent = Intent(this, SecondActivity::class.java)
startActivity(intent)

// Pass data to another screen
intent.putExtra("USERNAME", "John")
startActivity(intent)

// In SecondActivity — receive the data
val username = intent.getStringExtra("USERNAME")

## 📋 12. ListView / RecyclerView (Displaying a List)
Simple ListView:
kotlinval items = arrayOf("Apple", "Banana", "Cherry")

val listView = findViewById<ListView>(R.id.listView)
val adapter = ArrayAdapter(this, android.R.layout.simple_list_item_1, items)
listView.adapter = adapter

## ⚡ Quick Reference — Common Mistakes to Avoid
MistakeFixForgetting setContentView()App crashes — always include itUsing val when you need to reassignUse var insteadForgetting .toString() on EditTextetName.text alone won't work as a StringNot declaring Activity in ManifestApp crashes on navigationUsing px instead of dp/spUI looks broken on different phones

## 🧩 The Big Picture Flow
User taps button (XML)
        ↓
setOnClickListener fires (Kotlin)
        ↓
Code runs (get input, do logic, update UI)
        ↓
UI updates (TextView changes, Toast shows, etc.)
