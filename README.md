# Hi, I’m Balaga Yaswanth 👋

**Software developer** · Python & JavaScript · Applied AI & data analytics

I’m a Computer Science and Engineering graduate. I build web apps for everyday tasks, like ordering from a local food shop, and use Python to explore how models interpret images and audio.

[Connect on LinkedIn](https://www.linkedin.com/in/balagayaswanth/) · [All repositories](https://github.com/yaswanth-005?tab=repositories)

## Selected projects

<p align="center">
  <a href="https://github.com/yaswanth-005/BSK-Food-Ordering-System"><img width="32%" src="https://repository-images.githubusercontent.com/1521361571/2f14daa5-bf1b-4d4e-b40e-8e9dd1784344" alt="BSK Pani Poori repository"></a>
  <a href="https://github.com/yaswanth-005/Lung-Cancer-Segmentation-U-Net"><img width="32%" src="https://repository-images.githubusercontent.com/1308394975/2f1bd3ab-b85f-4936-a7a7-a1a1b27c3b5c" alt="Lung Cancer Segmentation repository"></a>
  <a href="https://github.com/yaswanth-005/Passwordless-Auth-System"><img width="32%" src="https://repository-images.githubusercontent.com/1128355693/9161b59d-cc0d-4302-96ad-5ba65cba7174" alt="SecurePass repository"></a>
</p>

### BSK Pani Poori · Mobile ordering

I built a QR menu for a food shop in Narasannapeta. Customers choose from seven dishes, see the delivery fee and send an itemized order through WhatsApp. They can type their address if they prefer to keep location access off.

**Try the cart** · One normal and one masala pani poori come to ₹60 including delivery. The live site serves real customers, so use the local preview to test checkout without contacting the shop.

[**Live shop**](https://famous-parfait-c90e0a.netlify.app/) · [Source code](https://github.com/yaswanth-005/BSK-Food-Ordering-System) · [Release notes](https://github.com/yaswanth-005/BSK-Food-Ordering-System/releases/tag/v1.0.0) · [Mobile view](https://github.com/yaswanth-005/BSK-Food-Ordering-System/blob/main/docs/mobile.jpg) · [Cart](https://github.com/yaswanth-005/BSK-Food-Ordering-System/blob/main/docs/cart.jpg)

### Lung Cancer Segmentation · Computer vision

I connected a U-Net model to a Flask interface so users can upload a sample lung image and inspect the predicted mask. After 20 training epochs, the model scored **0.778 Dice** and **0.638 IoU** on the validation set. Both metrics measure how closely the prediction overlaps the reference mask.

This is an educational demo. Use de-identified sample images only. The results are unsuitable for medical diagnosis.

[**Live demo**](https://lung-cancer-segmentation-using-deep.onrender.com/) · [Source code](https://github.com/yaswanth-005/Lung-Cancer-Segmentation-U-Net) · [Release notes](https://github.com/yaswanth-005/Lung-Cancer-Segmentation-U-Net/releases/tag/v1.0.0)

### SecurePass · Face and voice verification

I adapted [Lavanya Balaga’s SecurePass](https://github.com/lavanya-0005/SecurePass-Passwordless-Authentication) to demonstrate biometric matching in the browser. Register a test alias, try a second sample and review the result in the dashboard. You can export the login history as a PDF or Excel report.

The browser demo keeps profiles in the current tab. The local Flask edition stores records in SQLite. This academic prototype lacks liveness checks, so use it only with test accounts.

[**Live demo**](https://yaswanth-005.github.io/Passwordless-Auth-System/docs/) · [Source code](https://github.com/yaswanth-005/Passwordless-Auth-System) · [Release notes](https://github.com/yaswanth-005/Passwordless-Auth-System/releases/tag/v1.0.0)

## Tools I use

| Area | Technologies |
| --- | --- |
| Web development | JavaScript, HTML, CSS, Python, Flask, SQLite |
| Machine learning | TensorFlow, Keras, NumPy, Jupyter Notebook |
| Image and audio processing | OpenCV, face-api.js, Librosa, Web Audio API |
| Development and deployment | Git, GitHub, VS Code, GitHub Pages, Netlify, Render |
