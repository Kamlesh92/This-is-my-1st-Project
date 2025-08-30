//activity_login.xml part
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent" android:layout_height="match_parent"
    android:orientation="vertical"  android:gravity="center" android:padding="16dp">

    <EditText
        android:id="@+id/etUsername"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Username"
        android:minHeight="48dp" />

    <EditText
        android:id="@+id/etPassword"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="10dp"
        android:hint="Password"
        android:inputType="textPassword"
        android:minHeight="48dp" />

    <Button
        android:id="@+id/btnLogin" android:layout_width="match_parent"
        android:layout_height="wrap_content" android:text="Login"
        android:layout_marginTop="20dp"/>
</LinearLayout>
_________________________________________________________________________________________________________________________________________________
//LoginActivity.java contant
package com.example.airlinereservationsystem5;

import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;

public class LoginActivity extends AppCompatActivity {

    EditText etUsername, etPassword;
    Button btnLogin;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_login);

        etUsername = findViewById(R.id.etUsername);
        etPassword = findViewById(R.id.etPassword);
        btnLogin = findViewById(R.id.btnLogin);

        btnLogin.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                String username = etUsername.getText().toString().trim();
                String password = etPassword.getText().toString().trim();

                if (username.equals("user") && password.equals("pass")) {
                    // Login success
                    Intent intent = new Intent(LoginActivity.this, TripDetailActivity.class);
                    startActivity(intent);
                    finish();
                } else {
                    Toast.makeText(LoginActivity.this, "Invalid Credentials", Toast.LENGTH_SHORT).show();
                }
            }
        });
    }
}
___________________________________________________________________________________________________________________________________
//activity_trip_detail.xml contant

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="16dp">

    <AutoCompleteTextView
        android:id="@+id/actvFrom"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:completionThreshold="1"
        android:hint="From"
        android:minHeight="48dp" />

    <AutoCompleteTextView
        android:id="@+id/actvTo"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="10dp"
        android:completionThreshold="1"
        android:hint="To"
        android:minHeight="48dp" />

    <EditText
        android:id="@+id/etDate"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="10dp"
        android:focusable="false"
        android:hint="Select Date"
        android:minHeight="48dp" />

    <Button
        android:id="@+id/btnNext"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Next"
        android:layout_marginTop="20dp"/>
</LinearLayout>
______________________________________________________________________________________________________________------------
//TripDetailActivity.java

package com.example.airlinereservationsystem5;

import android.app.DatePickerDialog;
import android.content.Intent;
import android.os.Bundle;
import android.widget.AutoCompleteTextView;
import android.widget.ArrayAdapter;
import android.widget.Button;
import android.widget.DatePicker;
import android.widget.EditText;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

import java.util.Calendar;

public class TripDetailActivity extends AppCompatActivity {

    AutoCompleteTextView actvFrom, actvTo;
    EditText etDate;
    Button btnNext;

    String[] indiaAirports = {
            "Delhi (DEL)", "Mumbai (BOM)", "Chennai (MAA)", "Kolkata (CCU)",
            "Bengaluru (BLR)", "Hyderabad (HYD)", "Ahmedabad (AMD)", "Pune (PNQ)",
            "Goa (GOI)", "Jaipur (JAI)"
    };

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_trip_detail);

        actvFrom = findViewById(R.id.actvFrom);
        actvTo = findViewById(R.id.actvTo);
        etDate = findViewById(R.id.etDate);
        btnNext = findViewById(R.id.btnNext);

        ArrayAdapter<String> adapter = new ArrayAdapter<>(this,
                android.R.layout.simple_dropdown_item_1line, indiaAirports);

        actvFrom.setAdapter(adapter);
        actvTo.setAdapter(adapter);

        etDate.setOnClickListener(v -> {
            final Calendar c = Calendar.getInstance();
            int year = c.get(Calendar.YEAR);
            int month = c.get(Calendar.MONTH);
            int day = c.get(Calendar.DAY_OF_MONTH);

            DatePickerDialog dpd = new DatePickerDialog(this,
                    (view, year1, monthOfYear, dayOfMonth) -> {
                        String date = dayOfMonth + "/" + (monthOfYear + 1) + "/" + year1;
                        etDate.setText(date);
                    }, year, month, day);
            dpd.show();
        });

        btnNext.setOnClickListener(v -> {
            String from = actvFrom.getText().toString().trim();
            String to = actvTo.getText().toString().trim();
            String date = etDate.getText().toString().trim();

            if (from.isEmpty() || to.isEmpty() || date.isEmpty()) {
                Toast.makeText(this, "Please fill all fields", Toast.LENGTH_SHORT).show();
                return;
            }

            if (!isValidAirport(from)) {
                actvFrom.setError("Invalid 'From' airport");
                actvFrom.requestFocus();
                return;
            }
            if (!isValidAirport(to)) {
                actvTo.setError("Invalid 'To' airport");
                actvTo.requestFocus();
                return;
            }

            Intent intent = new Intent(TripDetailActivity.this, PassengerDetailActivity.class);
            intent.putExtra("from", from);
            intent.putExtra("to", to);
            intent.putExtra("date", date);
            startActivity(intent);
        });
    }

    private boolean isValidAirport(String input) {
        for (String a : indiaAirports) {
            if (a.equalsIgnoreCase(input)) return true;
        }
        return false;
    }
}
__________________________________________________________________________________________________________________________________________________________

//activity_passenger_detail.xml

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent" android:layout_height="match_parent"
    android:orientation="vertical"  android:gravity="center" android:padding="16dp">

    <EditText
        android:id="@+id/etPassengerName"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Passenger Name"
        android:minHeight="48dp" />

    <EditText
        android:id="@+id/etPassengerAge"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="10dp"
        android:hint="Passenger Age"
        android:inputType="number"
        android:minHeight="48dp" />

    <EditText
        android:id="@+id/etPassengerPassport"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="10dp"
        android:hint="Passport Number"
        android:minHeight="48dp" />

    <Button
        android:id="@+id/btnNextPassenger"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Next"
        android:layout_marginTop="20dp"/>

</LinearLayout>

______________________________________________________________________________________________________________________________

//PassengerDetailActivity.java

package com.example.airlinereservationsystem5;

import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

public class PassengerDetailActivity extends AppCompatActivity {

    EditText etPassengerName, etPassengerAge, etPassengerPassport;
    Button btnNextPassenger;

    String from, to, date;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_passenger_detail);

        etPassengerName = findViewById(R.id.etPassengerName);
        etPassengerAge = findViewById(R.id.etPassengerAge);
        etPassengerPassport = findViewById(R.id.etPassengerPassport);
        btnNextPassenger = findViewById(R.id.btnNextPassenger);

        // Get trip details from previous activity
        from = getIntent().getStringExtra("from");
        to = getIntent().getStringExtra("to");
        date = getIntent().getStringExtra("date");

        btnNextPassenger.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                String name = etPassengerName.getText().toString().trim();
                String age = etPassengerAge.getText().toString().trim();
                String passport = etPassengerPassport.getText().toString().trim();

                if (name.isEmpty() || age.isEmpty() || passport.isEmpty()) {
                    Toast.makeText(PassengerDetailActivity.this, "Please fill all passenger details", Toast.LENGTH_SHORT).show();
                    return;
                }

                Intent intent = new Intent(PassengerDetailActivity.this, FlightOptionsActivity.class);
                intent.putExtra("from", from);
                intent.putExtra("to", to);
                intent.putExtra("date", date);
                intent.putExtra("passengerName", name);
                intent.putExtra("passengerAge", age);
                intent.putExtra("passengerPassport", passport);
                startActivity(intent);
            }
        });
    }
}
_______________________________________________________________________________________________________________________________________________________________
//activity_flight_option.xml

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent" android:layout_height="match_parent"
    android:orientation="vertical" android:padding="16dp"
    android:gravity="center">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Select a Flight"
        android:textSize="22sp"
        android:textStyle="bold"
        android:layout_marginBottom="20dp"/>

    <RadioGroup
        android:id="@+id/flightRadioGroup"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <RadioButton
            android:id="@+id/flight1"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:minHeight="48dp"
            android:text="Indigo Airbus 101 (2h35min, $32) (Time 02:35pm)" />

        <RadioButton
            android:id="@+id/flight2"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:minHeight="48dp"
            android:text="Indigo Airbus 204 (3h, $32) (Time 11:20am)" />

        <RadioButton
            android:id="@+id/flight3"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:minHeight="48dp"
            android:text="SpiceJet 111 (3h15min, $28) (Time 02:00 pm)" />

        <RadioButton
            android:id="@+id/flight4"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:minHeight="48dp"
            android:text="Air India Boing 204 (2h45min, $25) (Time 08:35pm)" />
    </RadioGroup>

    <Button
        android:id="@+id/btnSelectFlight"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Select Flight"
        android:layout_marginTop="20dp"/>

</LinearLayout>
____________________________________________________________________________________________________________________________________________________________________

FlightOptionActivity.java

package com.example.airlinereservationsystem5;

import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.RadioButton;
import android.widget.RadioGroup;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;

public class FlightOptionsActivity extends AppCompatActivity {

    RadioGroup flightRadioGroup;
    Button btnSelectFlight;

    String from, to, date, passengerName, passengerAge, passengerPassport;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_flight_options);

        flightRadioGroup = findViewById(R.id.flightRadioGroup);
        btnSelectFlight = findViewById(R.id.btnSelectFlight);

        from = getIntent().getStringExtra("from");
        to = getIntent().getStringExtra("to");
        date = getIntent().getStringExtra("date");
        passengerName = getIntent().getStringExtra("passengerName");
        passengerAge = getIntent().getStringExtra("passengerAge");
        passengerPassport = getIntent().getStringExtra("passengerPassport");

        btnSelectFlight.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                int selectedId = flightRadioGroup.getCheckedRadioButtonId();

                if (selectedId == -1) {
                    Toast.makeText(FlightOptionsActivity.this, "Please select a flight", Toast.LENGTH_SHORT).show();
                    return;
                }

                RadioButton selectedRadioButton = findViewById(selectedId);
                String selectedFlightInfo = selectedRadioButton.getText().toString();

                // Extract price from selectedFlightInfo (e.g. "$32" or "$28")
                String price = extractPrice(selectedFlightInfo);

                Intent intent = new Intent(FlightOptionsActivity.this, PaymentActivity.class);
                intent.putExtra("from", from);
                intent.putExtra("to", to);
                intent.putExtra("date", date);
                intent.putExtra("passengerName", passengerName);
                intent.putExtra("passengerAge", passengerAge);
                intent.putExtra("passengerPassport", passengerPassport);
                intent.putExtra("flightInfo", selectedFlightInfo);
                intent.putExtra("flightPrice", price);
                startActivity(intent);
            }
        });
    }

    // Simple method to extract price (assumes price is in $XX format in text)
    private String extractPrice(String flightInfo) {
        // मसलन: "Indigo Airbus 101 (2h35min, $32) (Time 02:35pm)"
        int dollarIndex = flightInfo.indexOf("$");
        if (dollarIndex != -1) {
            int endIndex = flightInfo.indexOf(")", dollarIndex);
            if (endIndex == -1) endIndex = flightInfo.length();
            return flightInfo.substring(dollarIndex, endIndex).trim(); // "$32"
        }
        // यदि न मिले, तो default return करें
        return "$0";
    }
}
___________________________________________________________________________________________________________________________________________________________________

//activity_payment.xml

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent" android:layout_height="match_parent"
    android:orientation="vertical" android:gravity="center" android:padding="16dp">

    <TextView
        android:id="@+id/tvFlightInfo"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Flight Selected:"
        android:textSize="16sp"
        android:layout_marginBottom="12dp"/>

    <TextView
        android:id="@+id/tvPaymentAmount"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Amount to Pay: $0"
        android:textSize="18sp"
        android:layout_marginBottom="20dp"/>

    <Button
        android:id="@+id/btnPayNow"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Pay Now"/>

</LinearLayout>
_________________________________________________________________________________________________________________________________________________________________

//PaymentActivity.java

package com.example.airlinereservationsystem5;

import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

public class PaymentActivity extends AppCompatActivity {

    Button btnPayNow;
    TextView tvPaymentAmount, tvFlightInfo;

    String from, to, date, passengerName, passengerAge, passengerPassport, flightInfo, flightPrice;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_payment);

        btnPayNow = findViewById(R.id.btnPayNow);
        tvPaymentAmount = findViewById(R.id.tvPaymentAmount);
        tvFlightInfo = findViewById(R.id.tvFlightInfo);

        from = getIntent().getStringExtra("from");
        to = getIntent().getStringExtra("to");
        date = getIntent().getStringExtra("date");
        passengerName = getIntent().getStringExtra("passengerName");
        passengerAge = getIntent().getStringExtra("passengerAge");
        passengerPassport = getIntent().getStringExtra("passengerPassport");
        flightInfo = getIntent().getStringExtra("flightInfo");
        flightPrice = getIntent().getStringExtra("flightPrice");

        tvFlightInfo.setText("Flight Selected: " + flightInfo);
        tvPaymentAmount.setText("Amount to Pay: " + flightPrice);

        btnPayNow.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Toast.makeText(PaymentActivity.this, "Payment Successful", Toast.LENGTH_SHORT).show();

                Intent intent = new Intent(PaymentActivity.this, BookingConfirmationActivity.class);
                intent.putExtra("from", from);
                intent.putExtra("to", to);
                intent.putExtra("date", date);
                intent.putExtra("passengerName", passengerName);
                intent.putExtra("passengerAge", passengerAge);
                intent.putExtra("passengerPassport", passengerPassport);
                intent.putExtra("flightInfo", flightInfo);
                intent.putExtra("flightPrice", flightPrice);

                startActivity(intent);
                finish();
            }
        });
    }
}

___________________________________________________________________________________________________________________________________________________________________---

//activity_booking_confirmation.xml

<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent" android:layout_height="match_parent"
    android:gravity="center" android:padding="16dp">

    <LinearLayout
        android:layout_width="match_parent" android:layout_height="wrap_content"
        android:orientation="vertical" android:gravity="center">

        <TextView
            android:id="@+id/tvBookingDetails"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:textSize="16sp"
            android:gravity="center"
            android:textColor="#000000" />

        <Button
            android:id="@+id/btnCancelBooking"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Cancel Booking"
            android:backgroundTint="#FF0000"
            android:textColor="#FFFFFF"
            android:gravity="center"
            android:layout_marginTop="20dp" />
    </LinearLayout>
</ScrollView>

____________________________________________________________________________________________________________________________________________________________________

//BookingConfirmationActivity.java

package com.example.airlinereservationsystem5;

import android.content.DialogInterface;
import android.os.Bundle;
import android.widget.Button;
import android.widget.TextView;
import android.widget.Toast;
import android.app.AlertDialog;
import android.widget.EditText;

import androidx.appcompat.app.AppCompatActivity;

public class BookingConfirmationActivity extends AppCompatActivity {

    TextView tvBookingDetails;
    Button btnCancelBooking;

    String flightInfo, from, to, date, pnr, status;
    String passengerName, passengerAge, passengerPassport;
    String seatNumber = "32A";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_booking_confirmation);

        tvBookingDetails = findViewById(R.id.tvBookingDetails);
        btnCancelBooking = findViewById(R.id.btnCancelBooking);

        flightInfo = getIntent().getStringExtra("flightInfo");
        from = getIntent().getStringExtra("from");
        to = getIntent().getStringExtra("to");
        date = getIntent().getStringExtra("date");
        pnr = getIntent().getStringExtra("pnr");
        status = getIntent().getStringExtra("status");
        passengerName = getIntent().getStringExtra("passengerName");
        passengerAge = getIntent().getStringExtra("passengerAge");
        passengerPassport = getIntent().getStringExtra("passengerPassport");

        String bookingDetails = "Flight Selected: " + flightInfo + " (Seat No: " + seatNumber + ")\n" +
                "From: " + from + " To: " + to + "\n" +
                "Date: " + date + "\n" +
                "PNR: " + (pnr != null ? pnr : "PNR123456") + "\n" +
                "Status: " + (status != null ? status : "Confirmed") + "\n\n" +
                "Passenger Details:\n" +
                "Name: " + passengerName + "\n" +
                "Age: " + passengerAge + "\n" +
                "Passport No.: " + passengerPassport;

        tvBookingDetails.setText(bookingDetails);

        // Cancel button listener
        btnCancelBooking.setOnClickListener(view -> showCancelReasonDialog());
    }

    private void showCancelReasonDialog() {
        AlertDialog.Builder builder = new AlertDialog.Builder(this);
        builder.setTitle("Cancel Booking");

        final EditText input = new EditText(this);
        input.setHint("Reason for cancellation");
        builder.setView(input);

        builder.setPositiveButton("Confirm Cancel", (dialog, which) -> {
            String reason = input.getText().toString().trim();
            if (reason.isEmpty()) {
                Toast.makeText(BookingConfirmationActivity.this, "Please enter reason", Toast.LENGTH_SHORT).show();
            } else {
                proceedCancellation(reason);
            }
        });

        builder.setNegativeButton("Dismiss", (dialog, which) -> dialog.dismiss());

        builder.show();
    }

    private void proceedCancellation(String reason) {
        // यहां cancellation update कर सकते हैं
        Toast.makeText(this, "Booking Cancelled for reason: " + reason, Toast.LENGTH_LONG).show();
        // जरूरत हो तो activity बंद करें या कोई अन्य UI अपडेट करें
        finish();
    }
}

________________________________________________________________________________________________________________________________________________________________________

//activity_cancellation.xml

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent" android:layout_height="match_parent"
    android:orientation="vertical" android:gravity="center"
    android:padding="16dp">

    <TextView
        android:id="@+id/tvCancellationMessage"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Your booking has been cancelled."
        android:textSize="22sp"
        android:textStyle="bold"
        android:textColor="#FF0000"/>
</LinearLayout>

_____________________________________________________________________________________________________________________________________________________________-

//CancellationActivity.java

package com.example.airlinereservationsystem5;

import android.os.Bundle;
import androidx.appcompat.app.AppCompatActivity;

public class CancellationActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_cancellation);
    }
}

___________________________________________________________________________________________________________________________________________________________________

//AndroidMainifest.xml

<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.airlinereservationsystem5">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="AirlineReservationSystem5"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.AppCompat.Light.NoActionBar">

        <activity android:name=".CancellationActivity" />

        <activity android:name=".BookingConfirmationActivity" />

        <activity android:name=".PaymentActivity" />

        <activity android:name=".FlightOptionsActivity"/>


        <activity android:name=".PassengerDetailActivity" />

        <activity android:name=".TripDetailActivity" />

        <activity android:name=".LoginActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

    </application>

</manifest>
_______________________________________________________________________________________________________________________________________________________________________

//
