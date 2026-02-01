const messages = [
    "Are you sure?",
    "Really sure??",
    "Are you positive?",
    "Pookie please...",
    "Just think about it!",
    "If you say no, I will be really sad...",
    "I will be very very very sad...",
    "Ok fine, I will stop asking...",
    "Just kidding, say yes please! ❤️"
];

let messageIndex = 0;

function handleNoClick() {
    const noButton = document.querySelector('.no-button');
    const yesButton = document.querySelector('.yes-button');
    
    // Change text of no button
    noButton.textContent = messages[messageIndex];
    
    // Cycle through messages
    messageIndex = (messageIndex + 1) % messages.length;
    
    // Increase size of yes button
    const currentSize = parseFloat(window.getComputedStyle(yesButton).fontSize);
    yesButton.style.fontSize = `${currentSize * 1.5}px`;
    
    // Add pop animation reset
    yesButton.style.animation = 'none';
    yesButton.offsetHeight; /* trigger reflow */
    yesButton.style.animation = 'pop 0.3s ease-out';
}

function handleYesClick() {
    window.location.href = "yes_page.html";
}
:root {
    --primary-color: #ff4b6e;
    --hover-color: #ff8fa3;
    --bg-gradient: linear-gradient(45deg, #ff9a9e 0%, #fad0c4 99%, #fad0c4 100%);
    --glass-bg: rgba(255, 255, 255, 0.25);
    --glass-border: rgba(255, 255, 255, 0.5);
    --text-color: #2d3436;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Outfit', sans-serif;
    background: var(--bg-gradient);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
}

.container {
    position: relative;
    width: 100%;
    max-width: 600px;
    padding: 20px;
}

.card {
    background: var(--glass-bg);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    border: 1px solid var(--glass-border);
    border-radius: 24px;
    padding: 3rem 2rem;
    text-align: center;
    box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.15);
    animation: fadeIn 1s ease-out;
}

.title {
    font-size: 2.5rem;
    color: var(--text-color);
    margin-bottom: 1.5rem;
    font-weight: 800;
    text-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.gif-container {
    margin-bottom: 2rem;
    transition: transform 0.3s ease;
}

.gif-container:hover {
    transform: scale(1.05);
}

.cute-gif {
    border-radius: 12px;
    max-width: 100%;
    height: auto;
    box-shadow: 0 8px 16px rgba(0,0,0,0.1);
}

.buttons {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 1.5rem;
    flex-wrap: wrap;
    min-height: 80px; /* Space for growing button */
}

.btn {
    font-family: inherit;
    font-size: 1.2rem;
    padding: 12px 24px;
    border: none;
    border-radius: 50px;
    cursor: pointer;
    transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
    font-weight: 600;
}

.yes-button {
    background-color: var(--primary-color);
    color: white;
    box-shadow: 0 4px 15px rgba(255, 75, 110, 0.4);
}

.yes-button:hover {
    background-color: #ff2e56;
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(255, 75, 110, 0.5);
}

.no-button {
    background-color: white;
    color: var(--primary-color);
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
}

.no-button:hover {
    background-color: #f0f0f0;
    transform: translateY(-2px);
}

/* Animations */
@keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

@keyframes pop {
    0% { transform: scale(1); }
    50% { transform: scale(1.1); }
    100% { transform: scale(1); }
}

/* Floating Hearts Background (Optional dynamic elements) */
.heart {
    position: absolute;
    color: rgba(255, 255, 255, 0.5);
    animation: float 6s linear infinite;
    z-index: -1;
}

@keyframes float {
    0% { transform: translateY(110vh) scale(0); opacity: 0; }
    50% { opacity: 1; }
    100% { transform: translateY(-10vh) scale(1); opacity: 0; }
}

/* Response Page specific */
.celebrate-text {
    font-size: 1.5rem;
    color: #4a4a4a;
    margin-top: 1rem;
}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Be My Valentine?</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <div class="card glass">
            <h1 class="title">Will you be my Valentine? 🌹</h1>
            <div class="gif-container">
                <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExODg3NDc0MWcyMXI1ZDRlcXF6MHZ6eGt3eGt3eGt3eGt3eGt3eCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9cw/cLS1cfxvGOPVpf9g3y/giphy.gif" alt="Cute bear asking question" class="cute-gif">
            </div>
            <div class="buttons">
                <button class="btn yes-button" onclick="handleYesClick()">Yes</button>
                <button class="btn no-button" onclick="handleNoClick()">No</button>
            </div>
        </div>
    </div>
    <script src="script.js"></script>
</body>
</html>
