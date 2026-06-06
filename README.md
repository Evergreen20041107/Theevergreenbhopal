<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>दुकान की रेट लिस्ट</title>
    <style>
        /* टेबल को सुंदर बनाने के लिए बेसिक डिजाइन */
        .rate-container {
            max-width: 5000px;
            margin: 20px auto;
            font-family: Arial, sans-serif;
            padding: 10px;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }
        th, td {
            border: 1px solid #ddd;
            padding: 12px;
            text-align: left;
        }
        th {
            background-color: #4CAF50; /* हरा रंग आपकी दुकान की थीम के लिए */
            color: white;
            font-weight: bold;
        }
        tr:nth-child(even) {
            background-color: #f2f2f2;
        }
        .loading {
            text-align: center;
            font-size: 18px;
            color: #666;
        }
    </style>
</head>
<body>

<div class="rate-container">
    <h2>आज का ताजा भाव (Daily Rates)</h2>
    
    <!-- यहाँ रेट लिस्ट लोड होगी -->
    <div id="loading-text" class="loading">ताजा भाव लोड हो रहे हैं...</div>
    <table id="rate-table" style="display: none;">
        <thead>
            <tr>
                <th>फल / सब्जी (Item)</th>
                <th>आज का रेट (Price)</th>
            </tr>
        </thead>
        <tbody id="rate-list">
            <!-- यहाँ Google Sheet से आइटम अपने आप जुड़ेंगे -->
        </tbody>
    </table>
</div>

<script>
    // !! ध्यान दें: नीचे वाले लिंक की जगह अपना कॉपी किया हुआ Google Sheet CSV लिंक डालें !!
    const sheetCsvUrl = 'यहाँ_अपना_GOOGLE_SHEET_CSV_LINK_PASTE_करें';

    // CSV डेटा को टेबल में बदलने का फंक्शन
    async function fetchRates() {
        try {
            const response = await fetch(sheetCsvUrl);
            const data = await response.text();
            
            // लाइनों को अलग करना
            const rows = data.split('\n');
            const tbody = document.getElementById('rate-list');
            tbody.innerHTML = ''; // पुराना डेटा साफ़ करना

            // पहली लाइन हेडिंग (Item, Price) की होती है, इसलिए i=1 से शुरू कर रहे हैं
            for (let i = 1; i < rows.length; i++) {
                if (rows[i].trim() === '') continue; // अगर कोई लाइन खाली है तो छोड़ दें
                
                // कॉमा के आधार पर नाम और रेट अलग करना
                const columns = rows[i].split(',');
                const itemName = columns[0];
                const itemPrice = columns[1];

                // नई रो (Row) बनाना
                const tr = document.createElement('tr');
                tr.innerHTML = `<td>${itemName}</td><td>${itemPrice}</td>`;
                tbody.appendChild(tr);
            }

            // लोडिंग टेक्स्ट छुपाकर टेबल दिखाना
            document.getElementById('loading-text').style.display = 'none';
            document.getElementById('rate-table').style.display = 'table';

        } catch (error) {
            console.error('Error fetching sheet data:', error);
            document.getElementById('loading-text').innerText = 'रेट लोड करने में दिक्कत आ रही है, कृपया बाद में देखें।';
        }
    }

    // वेबसाइट खुलते ही फंक्शन को रन करना
    fetchRates();
</script>

</body>
</html>
