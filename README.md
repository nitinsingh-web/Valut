<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🔒 Private Secure Vault</title>
    <script src="https://cloudflare.com"></script>
    <style>
        body { font-family: Arial, sans-serif; background: #1a1a2e; color: #fff; padding: 15px; display: flex; justify-content: center; }
        .vault-container { background: #16162a; padding: 20px; border-radius: 12px; max-width: 450px; width: 100%; border: 1px solid #0f3460; box-shadow: 0 8px 24px rgba(0,0,0,0.5); }
        h2 { text-align: center; color: #e94560; margin-bottom: 15px; }
        input, textarea, button { width: 100%; padding: 12px; margin: 8px 0; border-radius: 6px; border: none; box-sizing: border-box; font-size: 15px; }
        input[type="password"], input[type="file"] { background: #0f3460; color: white; }
        textarea { background: #0f3460; color: white; height: 80px; resize: vertical; }
        button { background: #e94560; color: white; font-weight: bold; cursor: pointer; }
        button:hover { background: #ff4d6d; }
        .success-box { background: #1f402b; padding: 10px; border-radius: 5px; color: #52c41a; display: none; text-align: center; margin-top: 10px; }
    </style>
</head>
<body>

<div class="vault-container">
    <h2>🔒 Personal Secure Vault</h2>
    
    <label>1. Apni Master Key Daalein:</label>
    <input type="password" id="masterKey" placeholder="Apna lamba secret password likhein">

    <hr style="border-color:#0f3460; margin:15px 0;">

    <h3>📥 LOCK KAREIN (Data Chupayein)</h3>
    <textarea id="textToEncrypt" placeholder="Apna secret text ya notes yahan likhein..."></textarea>
    
    <label>Photo Chunein (Optional):</label>
    <input type="file" id="photoToEncrypt" accept="image/*">
    
    <button type="button" onclick="processLock()">🔐 Lock & Generate Code</button>
    <div id="lockSuccess" class="success-box">✅ Code ban gaya! Niche se copy karein.</div>

    <p>Generated Encrypted Code:</p>
    <textarea id="encryptedOutput" readonly placeholder="Yahan locked code aayega..."></textarea>

    <hr style="border-color:#0f3460; margin:15px 0;">

    <h3>📤 UNLOCK KAREIN (Data Dekhein)</h3>
    <textarea id="codeToDecrypt" placeholder="Saved encrypted code yahan paste karein..."></textarea>
    <button type="button" onclick="processUnlock()">🔓 Unlock My Data</button>

    <div id="decryptedTextOutput" style="margin-top:15px; color:#52c41a; font-weight:bold; white-space: pre-wrap;"></div>
    <div id="preview" style="margin-top:15px; text-align:center;"></div>
</div>

<script>
function processLock() {
    const key = document.getElementById("masterKey").value;
    const text = document.getElementById("textToEncrypt").value;
    const fileInput = document.getElementById('photoToEncrypt');
    
    if (!key) { alert("Kripya pehle Master Key (Password) daalein!"); return; }
    if (!text && !fileInput.files[0]) { alert("Kuch text likhein ya photo select karein!"); return; }

    if (fileInput.files[0]) {
        const reader = new FileReader();
        reader.onload = function(event) {
            const fullData = JSON.stringify({ text: text, photo: event.target.result });
            executeEncryption(fullData, key);
        };
        reader.readAsDataURL(fileInput.files[0]);
    } else {
        const fullData = JSON.stringify({ text: text, photo: "" });
        executeEncryption(fullData, key);
    }
}

function executeEncryption(rawData, key) {
    try {
        const encrypted = CryptoJS.AES.encrypt(rawData, key).toString();
        document.getElementById("encryptedOutput").value = encrypted;
        document.getElementById("lockSuccess").style.display = "block";
    } catch (e) {
        alert("Encryption fail ho gaya: " + e.message);
    }
}

function processUnlock() {
    const key = document.getElementById("masterKey").value;
    const encryptedText = document.getElementById("codeToDecrypt").value;
    
    if (!key || !encryptedText) { alert("Master Key aur Encrypted Code dono jaroori hain!"); return; }

    try {
        const decryptedBytes = CryptoJS.AES.decrypt(encryptedText, key);
        const decryptedData = decryptedBytes.toString(CryptoJS.enc.Utf8);
        
        if (!decryptedData) { alert("Galat Master Key! Data unlock nahi hua."); return; }
        
        const data = JSON.parse(decryptedData);
        document.getElementById("decryptedTextOutput").innerHTML = "📄 Aapka Text:\n" + data.text;
        
        const preview = document.getElementById("preview");
        preview.innerHTML = "";
        if (data.photo) {
            const img = document.createElement("img");
            img.src = data.photo;
            img.style.maxWidth = "100%";
            img.style.borderRadius = "8px";
            img.style.border = "2px solid #e94560";
            preview.appendChild(img);
        }
    } catch (e) {
        alert("Unlock fail! Password galat hai ya code adhura hai.");
    }
}
</script>

</body>
</html>
