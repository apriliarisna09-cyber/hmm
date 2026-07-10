<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Birthday Celebration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <div class="birthday-card">
            <div class="card-header">
                <h1>🎉 Happy Birthday! 🎉</h1>
                <p class="subtitle">Make a Wish and Blow the Candles!</p>
            </div>

            <div class="cake">
                <div class="candles">
                    <div class="candle" id="candle1">
                        <div class="flame"></div>
                    </div>
                    <div class="candle" id="candle2">
                        <div class="flame"></div>
                    </div>
                    <div class="candle" id="candle3">
                        <div class="flame"></div>
                    </div>
                </div>
                <div class="cake-body">
                    <div class="cake-layer"></div>
                    <div class="cake-layer"></div>
                </div>
            </div>

            <div class="wishes-section">
                <h2>Birthday Wishes</h2>
                <textarea id="wish" placeholder="Write your birthday wish here...">Wish you all the best</textarea>
                <button class="btn-primary" onclick="addWish()">Add Wish</button>
            </div>

            <div class="wishes-list" id="wishesList">
                <!-- Wishes will be displayed here -->
            </div>

            <div class="actions">
                <button class="btn-secondary" onclick="blowCandles()">🎂 Blow Candles</button>
                <button class="btn-secondary" onclick="resetCake()">Reset</button>
                <button class="btn-secondary" onclick="startConfetti()">🎊 Celebrate!</button>
            </div>

            <div class="birthday-info">
                <h3>Birthday Details</h3>
                <div class="info-group">
                    <label>Birthday Date:</label>
                    <input type="date" id="birthdayDate" value="2001-11-11" onchange="calculateAge()">
                </div>
                <div class="info-group">
                    <label>Name:</label>
                    <input type="text" id="personName" value="Dilovan" placeholder="Enter name">
                </div>
                <button class="btn-primary" onclick="updateInfo()">Update Info</button>
                <div id="ageDisplay" class="age-display"></div>
            </div>
        </div>
    </div>

    <canvas id="confettiCanvas"></canvas>

    <script src="script.js"></script>
</body>
</html>