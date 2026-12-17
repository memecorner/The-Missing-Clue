# The-Missing-Clue
A detective mystery game where players collect clues, investigate evidence, and identify the culprit.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Missing Clue | Detective Game</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #101522;
    color: #f5f5f5;
}

header {
    text-align: center;
    padding: 30px 15px;
    background: #1b2538;
    border-bottom: 3px solid #d4a44c;
}

header h1 {
    color: #e5b85c;
    margin-bottom: 8px;
}

.container {
    max-width: 900px;
    margin: 30px auto;
    padding: 20px;
}

.panel {
    background: #1b2538;
    padding: 22px;
    border-radius: 12px;
    margin-bottom: 20px;
    border: 1px solid #344057;
}

h2 {
    color: #e5b85c;
}

.clues {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 12px;
}

button {
    background: #d4a44c;
    color: #101522;
    border: none;
    padding: 12px 18px;
    border-radius: 7px;
    font-weight: bold;
    cursor: pointer;
    margin: 5px;
}

button:hover {
    background: #f0c66f;
}

button:disabled {
    background: #596174;
    color: white;
    cursor: not-allowed;
}

.clue-card {
    background: #27344b;
    padding: 15px;
    border-radius: 8px;
    text-align: center;
}

.suspect {
    background: #27344b;
    padding: 15px;
    border-radius: 8px;
    margin: 10px 0;
}

input[type="radio"] {
    margin-right: 10px;
}

#result {
    display: none;
    text-align: center;
}

footer {
    text-align: center;
    padding: 20px;
    color: #aab3c3;
}
</style>
</head>

<body>

<header>
    <h1>🕵️ THE MISSING CLUE</h1>
    <p>Every mystery has an answer. Find the truth!</p>
</header>

<div class="container">

    <section class="panel">
        <h2>📁 Case No. 001: The Missing Diamond</h2>
        <p>
            A valuable diamond has mysteriously disappeared
            from the city museum. Three people were present
            that evening.
        </p>
        <p><b>Your Mission:</b> Investigate the evidence,
        collect clues and identify the thief.</p>
    </section>

    <section class="panel">
        <h2>🔍 Investigate the Scene</h2>
        <p>Click each clue to investigate it.</p>

        <div class="clues">
            <div class="clue-card">
                <h3>👣 Footprints</h3>
                <p>Strange footprints near the display case.</p>
                <button onclick="findClue(0)">Investigate</button>
            </div>

            <div class="clue-card">
                <h3>📹 Security Camera</h3>
                <p>Something unusual in the camera records.</p>
                <button onclick="findClue(1)">Investigate</button>
            </div>

            <div class="clue-card">
                <h3>🔑 Spare Key</h3>
                <p>A spare key was found near the guard room.</p>
                <button onclick="findClue(2)">Investigate</button>
            </div>
        </div>
    </section>

    <section class="panel">
        <h2>📋 Collected Evidence</h2>
        <p id="count">Clues collected: 0/3</p>
        <ul id="evidence">
            <li>No evidence collected yet.</li>
        </ul>
    </section>

    <section class="panel">
        <h2>🕵️ Identify the Culprit</h2>
        <p>Who do you think stole the diamond?</p>

        <div class="suspect">
            <label>
                <input type="radio" name="suspect" value="Ava">
                <b>Ava – Museum Curator</b>
                <p>Had access to the diamond exhibition.</p>
            </label>
        </div>

        <div class="suspect">
            <label>
                <input type="radio" name="suspect" value="Ben">
                <b>Ben – Security Guard</b>
                <p>Was responsible for museum security.</p>
            </label>
        </div>

        <div class="suspect">
            <label>
                <input type="radio" name="suspect" value="Clara">
                <b>Clara – Art Restorer</b>
                <p>Was working near the exhibition hall.</p>
            </label>
        </div>

        <button onclick="accuse()">Submit Your Accusation</button>
    </section>

    <section class="panel" id="result">
        <h2 id="resultTitle"></h2>
        <p id="resultText"></p>
        <button onclick="location.reload()">Play Again</button>
    </section>

</div>

<footer>
    The Missing Clue | Detective Mystery Game
</footer>

<script>
const clues = [
    "The footprints match the boots worn by the security guard.",
    "The camera recording shows the security system was disabled using the guard room controls.",
    "The spare key has Ben's fingerprints on it."
];

let collected = [];

function findClue(index) {
    if (collected.includes(index)) return;

    collected.push(index);

    document.getElementById("count").textContent =
        "Clues collected: " + collected.length + "/3";

    const evidence = document.getElementById("evidence");

    if (collected.length === 1) {
        evidence.innerHTML = "";
    }

    const item = document.createElement("li");
    item.textContent = clues[index];
    evidence.appendChild(item);

    event.target.disabled = true;
    event.target.textContent = "Collected ✓";
}

function accuse() {
    const selected = document.querySelector(
        'input[name="suspect"]:checked'
    );

    if (!selected) {
        alert("Please select a suspect first!");
        return;
    }

    if (collected.length < 3) {
        alert("Investigate all three clues before making your accusation!");
        return;
    }

    const result = document.getElementById("result");

    result.style.display = "block";

    if (selected.value === "Ben") {
        document.getElementById("resultTitle").textContent =
            "🎉 Case Solved!";

        document.getElementById("resultText").textContent =
            "Excellent detective work! Ben, the security guard, stole the diamond. The footprints, camera records and spare key all revealed the truth.";
    } else {
        document.getElementById("resultTitle").textContent =
            "❌ Wrong Suspect!";

        document.getElementById("resultText").textContent =
            "That is not the culprit. The evidence points towards Ben, the security guard. Review the clues and try again!";
    }

    result.scrollIntoView({ behavior: "smooth" });
}
</script>

</body>
</html>
