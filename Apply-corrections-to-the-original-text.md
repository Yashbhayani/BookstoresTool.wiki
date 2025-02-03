<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grammar Correction API</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin-top: 50px;
            background-color: #f4f4f9;
        }
        h1 {
            color: #333;
        }
        .output {
            color: #4CAF50;
            font-size: 1.5em;
            font-weight: bold;
        }
        input, textarea {
            padding: 10px;
            font-size: 1.2em;
            width: 80%;
            margin-top: 20px;
        }
        button {
            padding: 10px 20px;
            font-size: 1.2em;
            background-color: #4CAF50;
            color: white;
            border: none;
            cursor: pointer;
        }
        button:hover {
            background-color: #45a049;
        }
        .suggestion {
            color: #FF5722;
            font-size: 1.1em;
            margin-top: 10px;
        }
    </style>
</head>
<body>
    <h1>Grammar Correction Using API</h1>

    <label for="input-text">Enter text to correct:</label><br>
    <textarea id="input-text" rows="4" cols="50" placeholder="Type a sentence..."></textarea><br>

    <button onclick="checkGrammar()">Correct Grammar</button>

    <h2>Corrected Text:</h2>
    <p id="corrected-text" class="output"></p>
    <p id="suggestion-text" class="suggestion"></p>

    <script>
        // Function to send text to LanguageTool API and get corrections
        async function checkGrammar() {
            const inputText = document.getElementById("input-text").value;

            // Prepare the request data for LanguageTool API
            const data = {
                text: inputText,
                language: "en-US" // You can change this for other languages
            };

            try {
                // Send the input text to LanguageTool API
                const response = await fetch('https://api.languagetool.org/v2/check', {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/x-www-form-urlencoded'
                    },
                    body: new URLSearchParams(data)
                });

                const result = await response.json();

                // Check if there are any suggestions from LanguageTool
                if (result.matches && result.matches.length > 0) {
                    let correctedText = inputText;

                    // Apply corrections to the original text
                    result.matches.forEach(match => {
                        // Apply the correction (simple version: just replace the first match)
                        correctedText = correctedText.slice(0, match.offset) +
                                        match.replacement + 
                                        correctedText.slice(match.offset + match.length);
                    });

                    // Display the corrected text
                    document.getElementById("corrected-text").textContent = correctedText;
                    document.getElementById("suggestion-text").textContent = "Suggested Corrections: " + result.matches.length + " issue(s) found.";
                } else {
                    // If no issues, display the original text as correct
                    document.getElementById("corrected-text").textContent = inputText;
                    document.getElementById("suggestion-text").textContent = "No grammar issues found!";
                }
            } catch (error) {
                console.error("Error checking grammar:", error);
                document.getElementById("corrected-text").textContent = "Error: Could not connect to the grammar checking service.";
            }
        }
    </script>
</body>
</html>
