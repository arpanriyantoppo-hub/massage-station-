<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Family Massage & Spa Station</title>
    <style>
        :root {
            --primary-teal: #4A9E9E;
            --bg-teal: #E6F2F2;
            --dark-text: #2C4E4E;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-teal);
            color: var(--dark-text);
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .header {
            background-color: var(--primary-teal);
            color: white;
            width: 100%;
            text-align: center;
            padding: 25px 0;
            border-bottom-left-radius: 20px;
            border-bottom-right-radius: 20px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        .header h1 {
            margin: 0;
            font-size: 24px;
        }

        .header p {
            margin: 5px 0 0 0;
            font-size: 13px;
            opacity: 0.9;
        }

        .container {
            width: 100%;
            max-width: 500px;
            padding: 15px;
            box-sizing: border-box;
        }

        .card {
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            margin-bottom: 20px;
        }

        .card h2 {
            margin-top: 0;
            font-size: 18px;
            border-bottom: 2px solid var(--bg-teal);
            padding-bottom: 8px;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: 600;
            font-size: 14px;
        }

        .form-group input, .form-group select {
            width: 100%;
            padding: 10px;
            border: 1px solid var(--primary-teal);
            border-radius: 6px;
            box-sizing: border-box;
            font-size: 14px;
        }

        .form-group input:disabled {
            background-color: #f0f0f0;
            border-color: #ccc;
        }

        .preview-box {
            display: flex;
            align-items: center;
            gap: 15px;
            margin: 15px 0;
            background: var(--bg-teal);
            padding: 10px;
            border-radius: 8px;
            display: none; /* Hidden until treatment is selected */
        }

        .preview-box img {
            width: 100px;
            height: 65px;
            object-fit: cover;
            border-radius: 6px;
        }

        .price-tag {
            font-size: 18px;
            font-weight: bold;
            color: var(--primary-teal);
        }

        .checkbox-group {
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 15px;
            font-weight: 600;
        }

        .checkbox-group input {
            width: 18px;
            height: 18px;
            cursor: pointer;
        }

        .btn {
            background-color: var(--primary-teal);
            color: white;
            border: none;
            width: 100%;
            padding: 12px;
            font-size: 16px;
            font-weight: bold;
            border-radius: 6px;
            cursor: pointer;
            transition: background 0.2s;
        }

        .btn:hover {
            background-color: #387d7d;
        }

        .table-responsive {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
            font-size: 14px;
        }

        th, td {
            padding: 10px;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }

        th {
            background-color: #f2f2f2;
        }

        .status-paid {
            color: green;
            font-weight: bold;
        }

        .status-unpaid {
            color: red;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <div class="header">
        <h1>🌿 Family Massage & Spa Station</h1>
        <p>Rates: Standard 10₹ | Full Body 50₹ (Cash Only)</p>
    </div>

    <div class="container">
        <!-- Booking Form Card -->
        <div class="card">
            <h2>Book a Treatment</h2>
            <form id="bookingForm">
                <div class="form-group">
                    <label for="name">Who is getting the treatment?</label>
                    <input type="text" id="name" required placeholder="Enter name">
                </div>

                <div class="form-group">
                    <label for="date">Pick Date</label>
                    <input type="date" id="date" required>
                </div>

                <div class="form-group">
                    <label for="time">Select Time Slot</label>
                    <select id="time" required>
                        <option value="" disabled selected>Choose a time...</option>
                        <option value="10:00 AM - 11:00 AM">10:00 AM - 11:00 AM</option>
                        <option value="11:30 AM - 12:30 PM">11:30 AM - 12:30 PM</option>
                        <option value="04:00 PM - 05:00 PM">04:00 PM - 05:00 PM</option>
                        <option value="05:30 PM - 06:30 PM">05:30 PM - 06:30 PM</option>
                        <option value="07:00 PM - 08:00 PM">07:00 PM - 08:00 PM</option>
                    </select>
                </div>

                <div class="form-group">
                    <label for="treatment">Select Treatment Type</label>
                    <select id="treatment" required onchange="updateTreatmentDetails()">
                        <option value="" disabled selected>Choose a treatment...</option>
                        <option value="Head Massage">💆‍♂️ Head Massage (scalp & tension)</option>
                        <option value="Facial Treatment">🧴 Facial Treatment (cleansing & skin)</option>
                        <option value="Leg Massage">🦵 Leg Massage (calf & thigh relief)</option>
                        <option value="Foot Reflexology">🦶 Foot Reflexology (pressure points)</option>
                        <option value="Palm & Hand Massage">🤚 Palm & Hand Massage (soothing)</option>
                        <option value="Full Body Massage">🧘 Full Body Massage (complete relaxation)</option>
                        <option value="Neck & Shoulder Relief">🩹 Neck & Shoulder Relief (knots)</option>
                    </select>
                </div>

                <!-- Dynamic Preview Area -->
                <div class="preview-box" id="previewBox">
                    <img id="treatmentImg" src="" alt="Treatment Image">
                    <span class="price-tag" id="priceTag"></span>
                </div>

                <div class="form-group">
                    <label for="payment">Payment Method</label>
                    <input type="text" id="payment" value="Cash" disabled>
                </div>

                <div class="checkbox-group">
                    <input type="checkbox" id="paidStatus">
                    <label for="paidStatus">Mark as Paid</label>
                </div>

                <button type="submit" class="btn">Confirm Booking</button>
            </form>
        </div>

        <!-- Schedule Log Card -->
        <div class="card">
            <h2>📅 Upcoming Log</h2>
            <div class="table-responsive">
                <table id="scheduleTable">
                    <thead>
                        <tr>
                            <th>Name</th>
                            <th>Date/Time</th>
                            <th>Treatment</th>
                            <th>Price</th>
                            <th>Status</th>
                        </tr>
                    </thead>
                    <tbody>
                        <!-- Bookings will appear here dynamically -->
                    </tbody>
                </table>
            </div>
        </div>
    </div>

    <script>
        // Database to store image paths and calculations
        const treatmentData = {
            "Head Massage": { price: 10, img: "https://images.unsplash.com/photo-1519699047748-de8e457a634e?w=400" },
            "Facial Treatment": { price: 10, img: "https://images.unsplash.com/photo-1512290923902-8a9f81dc236c?w=400" },
            "Leg Massage": { price: 10, img: "https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?w=400" },
            "Foot Reflexology": { price: 10, img: "https://images.unsplash.com/photo-1519699047748-de8e457a634e?w=400" },
            "Palm & Hand Massage": { price: 10, img: "https://images.unsplash.com/photo-1611591437281-460bfbe1220a?w=400" },
            "Full Body Massage": { price: 50, img: "https://images.unsplash.com/photo-1600334089648-b0d9d3028eb2?w=400" },
            "Neck & Shoulder Relief": { price: 10, img: "https://images.unsplash.com/photo-1540555700478-4be289fbecef?w=400" }
        };

        let appointments = [];

        // Function to change images and prices live
        function updateTreatmentDetails() {
            const selected = document.getElementById("treatment").value;
            const previewBox = document.getElementById("previewBox");
            const imgElement = document.getElementById("treatmentImg");
            const priceElement = document.getElementById("priceTag");

            if (treatmentData[selected]) {
                imgElement.src = treatmentData[selected].img;
                priceElement.innerText = "Price: " + treatmentData[selected].price + "₹";
                previewBox.style.display = "flex";
            }
        }

        // Handle Form Submission and Double-booking checks
        document.getElementById("bookingForm").addEventListener("submit", function(e) {
            e.preventDefault();

            const name = document.getElementById("name").value;
            const date = document.getElementById("date").value;
            const time = document.getElementById("time").value;
            const treatment = document.getElementById("treatment").value;
            const isPaid = document.getElementById("paidStatus").checked;

            // Check if slot is taken
            const isConflict = appointments.some(appt => appt.date === date && appt.time === time);
            if (isConflict) {
                alert("⚠️ Slot Already Taken! Sorry, " + time + " on " + date + " is already booked.");
                return;
            }

            // Save appointment data
            const price = treatmentData[treatment].price + "₹";
            const statusText = isPaid ? "<span class='status-paid'>Paid ✅</span>" : "<span class='status-unpaid'>Unpaid ⏳</span>";
            
            appointments.push({ date, time });

            // Insert a new row into the table layout
            const tbody = document.querySelector("#scheduleTable tbody");
            const newRow = tbody.insertRow();
            newRow.innerHTML = `
                <td><b>${name}</b></td>
                <td>${date}<br><small style="color:#666">${time}</small></td>
                <td>${treatment}</td>
                <td><b>${price}</b></td>
                <td>${statusText}</td>
            `;

            // Clear input fields for next use
            document.getElementById("bookingForm").reset();
            document.getElementById("previewBox").style.display = "none";
            alert("Booking Successful! 🎉");
        });
    </script>
</body>
</html>
