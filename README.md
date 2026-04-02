[adminbkshine.html](https://github.com/user-attachments/files/26434089/adminbkshine.html)
<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>B.K SHINE - Admin Console</title>
    
    <script src="https://www.gstatic.com/firebasejs/9.6.10/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.6.10/firebase-firestore-compat.js"></script>

    <style>
        :root { --primary: #7e3ff2; --bg: #1a1c23; --card: #24262d; --text: #e5e7eb; --success: #00ac47; }
        body { font-family: 'Inter', sans-serif; background: var(--bg); color: var(--text); margin: 0; display: flex; }
        
        .sidebar { width: 260px; background: var(--card); height: 100vh; padding: 20px; border-right: 1px solid #333; }
        .main { flex: 1; padding: 40px; overflow-y: auto; }
        
        .card { background: var(--card); padding: 20px; border-radius: 12px; border: 1px solid #333; margin-bottom: 20px; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; background: var(--card); }
        th, td { padding: 15px; text-align: left; border-bottom: 1px solid #333; }
        th { color: var(--primary); font-size: 14px; text-transform: uppercase; }
        
        .btn { padding: 10px 15px; border-radius: 6px; border: none; cursor: pointer; font-weight: bold; transition: 0.3s; }
        .btn-confirm { background: var(--success); color: white; }
        .btn-wallet { background: var(--primary); color: white; margin-top: 10px; width: 100%; }
        .input { background: #2d2f36; border: 1px solid #444; color: white; padding: 12px; border-radius: 6px; width: 100%; margin-bottom: 10px; box-sizing: border-box; }
        
        .status-pending { color: #f1c40f; font-weight: bold; }
        .status-done { color: var(--success); font-weight: bold; }
    </style>
</head>
<body>

    <div class="sidebar">
        <h2 style="color: var(--primary);">B.K ADMIN</h2>
        <div style="margin-top: 30px;">
            <p style="font-size: 12px; color: #888;">MANAGEMENT</p>
            <div style="cursor:pointer; padding:10px 0;">📊 Dashboard</div>
            <div style="cursor:pointer; padding:10px 0; color:var(--primary);">📦 Live Orders</div>
        </div>
    </div>

    <div class="main">
        <h1>Admin Control Center</h1>

        <div class="card">
            <h3>Update User Wallet 💰</h3>
            <div style="display: flex; gap: 10px;">
                <input type="text" id="target-mobile" class="input" placeholder="User Mobile No.">
                <input type="number" id="add-amt" class="input" placeholder="Amount (₹)">
            </div>
            <button class="btn btn-wallet" onclick="updateWallet()">Update Balance & Notify User</button>
        </div>

        <div class="card">
            <h3>Recent Orders (Real-Time)</h3>
            <table>
                <thead>
                    <tr>
                        <th>ID</th>
                        <th>Mobile</th>
                        <th>Amount</th>
                        <th>Address</th>
                        <th>Map Link</th>
                        <th>Action</th>
                    </tr>
                </thead>
                <tbody id="order-list">
                    </tbody>
            </table>
        </div>
    </div>

    <script>
        // --- FIREBASE CONFIG (Wahi jo user site mein tha) ---
        const firebaseConfig = {
            apiKey: "AIzaSyBW4aU18IMejxRMj-PjV1iMQGBkIRsKMKM",
            authDomain: "bk-shine-panel.firebaseapp.com",
            projectId: "bk-shine-panel",
            storageBucket: "bk-shine-panel.firebasestorage.app",
            messagingSenderId: "180034902686",
            appId: "1:180034902686:web:345bf98dd4e5216f86b98f"
        };
        firebase.initializeApp(firebaseConfig);
        const db = firebase.firestore();

        // --- 1. LIVE ORDERS FETCH KARNA ---
        db.collection("orders").orderBy("time", "desc").onSnapshot((snapshot) => {
            const list = document.getElementById('order-list');
            list.innerHTML = ""; // Clear old data

            snapshot.forEach((doc) => {
                const data = doc.data();
                list.innerHTML += `
                    <tr>
                        <td>${doc.id.substring(0,5)}</td>
                        <td>${data.mobile}</td>
                        <td>₹${data.amount}</td>
                        <td style="font-size:12px;">${data.address || 'N/A'}</td>
                        <td><a href="${data.location}" target="_blank" style="color:var(--primary);">📍 Open Map</a></td>
                        <td>
                            <button class="btn btn-confirm" onclick="deleteOrder('${doc.id}')">Complete ✅</button>
                        </td>
                    </tr>
                `;
            });
        });

        // --- 2. WALLET UPDATE KARNA ---
        async function updateWallet() {
            const mobile = document.getElementById('target-mobile').value;
            const amount = parseInt(document.getElementById('add-amt').value);

            if(!mobile || !amount) return alert("Pehle data bharein!");

            try {
                // User ke document mein balance add karna
                await db.collection("users").doc(mobile).set({
                    balance: firebase.firestore.FieldValue.increment(amount),
                    lastUpdate: firebase.firestore.FieldValue.serverTimestamp()
                }, { merge: true });

                alert("Wallet Update Ho Gaya!");
                
                // WhatsApp notification link
                const msg = encodeURIComponent(`Hi! Aapke B.K SHINE wallet mein ₹${amount} add kar diye gaye hain. Shukriya!`);
                window.open(`https://wa.me/91${mobile}?text=${msg}`);
            } catch (e) {
                alert("Error: " + e.message);
            }
        }

        // --- 3. ORDER COMPLETE KARNA ---
        async function deleteOrder(id) {
            if(confirm("Kya ye order complete ho gaya hai?")) {
                await db.collection("orders").doc(id).delete();
            }
        }
    </script>
</body>
</html>
