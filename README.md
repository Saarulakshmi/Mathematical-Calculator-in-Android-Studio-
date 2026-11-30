# Mathematical-Calculator-in-Android-Studio-
To design and develop a mathematical calculator application using Android Studio that performs basic arithmetic operations such as addition, subtraction, multiplication and division through a user-friendly graphical interface.

EXPERIMENT: MATHEMATICAL CALCULATOR USING ANDROID STUDIO
# AIM
To design and develop a mathematical calculator application using Android Studio that performs basic arithmetic operations such as addition, subtraction, multiplication and division through a user-friendly graphical interface.

# SOFTWARE REQUIREMENTS
•	Android Studio
•	Java Programming Language
•	XML Layout Editor
•	Android Emulator or Android Mobile
•	Android SDK

# THEORY
Android Studio is an Integrated Development Environment (IDE) used to develop Android applications. Android applications can be developed using Java and XML.
A mathematical calculator application consists of graphical user interface elements such as:
•	EditText – To enter numerical values.
•	Button – To select arithmetic operations.
•	TextView – To display the calculated result.
Java event-handling methods are used to perform the selected mathematical operations when the user clicks the corresponding buttons.

# PROCEDURE
1.	Open Android Studio.
2.	Select New Project and choose Empty Views Activity.
3.	Enter the project name as MathematicalCalculator.
4.	Select Java as the programming language.
5.	Design the user interface using XML Layout Editor.
6.	Add two EditText fields to enter numerical values.
7.	Add four buttons for Addition, Subtraction, Multiplication and Division.
8.	Add a TextView to display the result.
9.	Open MainActivity.java and write the Java program to perform arithmetic operations.
10.	Use setOnClickListener() to handle button-click events.
11.	Execute the application using an Android Emulator or physical Android device.
12.	Enter two numbers and select the required arithmetic operation.
13.	Verify the displayed result.

# ALGORITHM
1.	Start the application.
2.	Initialize the user interface components.
3.	Accept two numerical inputs from the user.
4.	Select the required arithmetic operation.
5.	Convert the input values into numerical data types.
6.	Perform the selected arithmetic operation.
7.	Check for division by zero when division is selected.
8.	Display the calculated result.
9.	Repeat the process for another operation.
10.	Stop.

# PROGRAM
# XML CODE
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="20dp">

        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Mathematical Calculator"
            android:textSize="25sp"
            android:textStyle="bold"
            android:gravity="center"
            android:padding="12dp" />

        <EditText
            android:id="@+id/number1"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Enter first number"
            android:inputType="numberDecimal|numberSigned" />

        <EditText
            android:id="@+id/number2"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Enter second number"
            android:inputType="numberDecimal|numberSigned" />

        <TextView
            android:id="@+id/result"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Result: "
            android:textSize="22sp"
            android:padding="16dp" />

        <Button
            android:id="@+id/add"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Addition (+)" />

        <Button
            android:id="@+id/subtract"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Subtraction (-)" />

        <Button
            android:id="@+id/multiply"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Multiplication (×)" />

        <Button
            android:id="@+id/divide"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Division (÷)" />

        <Button
            android:id="@+id/square"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Square of First Number" />

        <Button
            android:id="@+id/squareRoot"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Square Root of First Number" />

        <Button
            android:id="@+id/percentage"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Percentage (First % of Second)" />

    </LinearLayout>
    </ScrollView>
# KOTLIN CODE
import android.os.Bundle
import android.widget.Button
import android.widget.EditText
import android.widget.TextView
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import kotlin.math.sqrt

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val num1 = findViewById<EditText>(R.id.number1)
        val num2 = findViewById<EditText>(R.id.number2)
        val result = findViewById<TextView>(R.id.result)

        val add = findViewById<Button>(R.id.add)
        val subtract = findViewById<Button>(R.id.subtract)
        val multiply = findViewById<Button>(R.id.multiply)
        val divide = findViewById<Button>(R.id.divide)
        val square = findViewById<Button>(R.id.square)
        val squareRoot = findViewById<Button>(R.id.squareRoot)
        val percentage = findViewById<Button>(R.id.percentage)

        fun getFirst(): Double? {
            return num1.text.toString().toDoubleOrNull()
        }

        fun getSecond(): Double? {
            return num2.text.toString().toDoubleOrNull()
        }

        add.setOnClickListener {
            val a = getFirst()
            val b = getSecond()

            if (a != null && b != null) {
                result.text = "Result: ${a + b}"
            } else {
                result.text = "Enter both numbers"
            }
        }

        subtract.setOnClickListener {
            val a = getFirst()
            val b = getSecond()
if (a != null && b != null) {
                result.text = "Result: ${a - b}"
            } else {
                result.text = "Enter both numbers"
            }
        }

        multiply.setOnClickListener {
            val a = getFirst()
            val b = getSecond()

            if (a != null && b != null) {
                result.text = "Result: ${a * b}"
            } else {
                result.text = "Enter both numbers"
            }
        }

        divide.setOnClickListener {
            val a = getFirst()
            val b = getSecond()

            if (a == null || b == null) {
                result.text = "Enter both numbers"
            } else if (b == 0.0) {
                result.text = "Cannot divide by zero"
            } else {
                result.text = "Result: ${a / b}"
            }
        }

        square.setOnClickListener {
            val a = getFirst()

            if (a != null) {
                result.text = "Square: ${a * a}"
            } else {
                result.text = "Enter the first number"
            }
        }

        squareRoot.setOnClickListener {
            val a = getFirst()

            if (a == null) {
                result.text = "Enter the first number"
            } else if (a < 0) {
                result.text = "No real square root for a negative number"
            } else {
                result.text = "Square Root: ${sqrt(a)}"
            }
        }

        percentage.setOnClickListener {
            val a = getFirst()
            val b = getSecond()

            if (a != null && b != null) {
                result.text = "Result: ${a / 100 * b}"
            } else {
                result.text = "Enter both numbers"
            }
        }
    }
}


# EXPECTED OUTPUT
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/c2cdeb7d-c173-4a67-985b-62e62d0b4ecc" />


# APPLICATION FEATURES
•	Simple and user-friendly interface.
•	Performs four basic arithmetic operations.
•	Accepts numerical inputs from users.
•	Displays calculated results instantly.
•	Handles division-by-zero errors.

# RESULT
Thus, the Mathematical Calculator application was successfully designed and developed using Android Studio with Java and XML. The application performs addition, subtraction, multiplication and division and displays the corresponding results successfully.

# CONCLUSION
The experiment provides practical knowledge of Android application development, XML-based user interface design, Java programming, and event handling using Android Studio.

