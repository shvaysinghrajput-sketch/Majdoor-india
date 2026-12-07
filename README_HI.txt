MAJDOOR INDIA - Termux starter app

जरूरी सूचना:
यह शुरुआती MVP/demo है। इसमें मोबाइल नंबर और भूमिका से demo login है, असली SMS OTP नहीं। पेमेंट और 10% कमीशन का हिसाब demo ledger में दर्ज होता है; कोई असली UPI/card payment, escrow, bank transfer या withdrawal नहीं होता। असली लॉन्च से पहले Firebase Phone Auth/OTP, production database, HTTPS, privacy policy, worker/customer verification और RBI/पेमेंट गेटवे के नियमों के अनुसार अधिकृत marketplace split-settlement/payout integration जरूरी है।

Termux में चलाने के तरीके:
1. Termux खोलें और Node.js स्थापित करें:
   pkg update -y && pkg upgrade -y
   pkg install nodejs-lts unzip -y
2. ZIP को फोन के Download फोल्डर में रखें। फिर:
   termux-setup-storage
   cd ~/storage/downloads
   unzip majdoor-india.zip
   cd majdoor-india
3. Dependencies और ऐप चलाएं:
   npm install
   npm start
4. Chrome में खोलें:
   http://127.0.0.1:3000

सर्वर बंद करने के लिए Termux में Ctrl+C दबाएं।
डेटा data.json में सेव होता है। इसे किसी के साथ साझा न करें; इसमें फोन नंबर शामिल हैं।

अगला production चरण:
- Firebase Authentication से OTP
- सुरक्षित backend/database और role-based authorization
- Razorpay Route/Cashfree Payout जैसे अधिकृत provider का marketplace onboarding
- भुगतान कस्टमर से provider के जरिए लेना, काम पूरा होने/दोनों पक्षों की पुष्टि के बाद 10% platform fee और 90% worker settlement
- बैंक खाते की KYC/verification, dispute/refund प्रक्रिया, audit logs और सुरक्षा परीक्षण
