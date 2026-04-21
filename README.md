
# 🦷 AI Dentist Appointment Chatbot

An intelligent AI-powered chatbot that helps users identify dental problems, recommends the right specialist, provides basic advice, and books appointments seamlessly.

---

## 🚀 Features

* 🤖 **AI-based Intent Detection** using LSTM (Deep Learning)
* 🦷 **Dental Problem Classification**
* 👨‍⚕️ **Doctor Recommendation System**
* 💡 **Basic Dental Advice / Guidance**
* 📅 **Appointment Booking (Date & Time)**
* 💬 Interactive Chat Interface (CLI-based)

---

## 🧠 Tech Stack

* **Language:** Python
* **Libraries:** TensorFlow / Keras, NumPy
* **NLP:** Tokenization & Sequence Padding
* **Model:** LSTM Neural Network

---

## 📂 Project Structure

```
dentist-ai-chatbot/
│── app.py                # Main chatbot script
│── intents.json          # Training dataset (intents)
│── model.h5              # Trained AI model
│── tokenizer.pkl         # Tokenizer file
│── README.md             # Project documentation
```

---

## ⚙️ How It Works

1. User enters a query (e.g., "I have tooth pain")
2. Text is tokenized and converted into sequences
3. LSTM model predicts the **intent (tag)**
4. Bot:

   * Suggests appropriate dentist 👨‍⚕️
   * Provides advice 💡
   * Books appointment 📅

---

## ▶️ Installation & Setup

### 1. Clone the repository

```
git clone https://github.com/your-username/dentist-ai-chatbot.git
cd dentist-ai-chatbot
```

### 2. Install dependencies

```
pip install tensorflow numpy
```

### 3. Run the chatbot

```
python app.py
```

---

## 💬 Sample Interaction

```
You: Hi
Bot: Hello! Welcome to SmileCare Dental Clinic 😊

You: I have tooth pain
Bot: You may need a General Dentist...
🦷 Recommended Doctor: General Dentist

You: Book appointment
Bot: Enter date: 2026-04-22
Bot: Enter time: 17:00

✅ Appointment Confirmed!
Doctor: General Dentist
Date: 2026-04-22
Time: 17:00
```

---

## 📸 Screenshots (Optional)

*Add screenshots of your chatbot here for better presentation*

---

## 🔥 Future Improvements

* 🌐 Web App (Flask / React UI)
* 🎤 Voice-based chatbot
* 🧠 Integration with Generative AI (LLMs)
* 🗄️ Database for storing appointments
* 📱 Mobile App version

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repo and submit a pull request.

---

## 📜 License

This project is open-source and available under the MIT License.

---

## 👩‍💻 Author

**Kratika Singh**
B.Tech CSE | Aspiring Software Engineer

---

⭐ If you found this project useful, please give it a star!
