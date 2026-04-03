# 🍽️ AI Restaurant Order Bot (n8n)

An intelligent chatbot built using n8n that automates restaurant order taking.
This bot interacts with customers, takes food orders, collects delivery details, and confirms orders instantly.

---

## 🚀 Features

* 🤖 AI-powered conversation
* 🍕 Takes food orders automatically
* 📋 Collects customer details:

  * Name
  * Phone Number
  * Address
* 🧾 Order summary & confirmation
* 🔔 Integration with Telegram / WhatsApp
* ⚡ Fully automated workflow

---

## 🛠️ Tech Stack

* n8n – Workflow automation
* Messaging APIs – Telegram / WhatsApp
* JSON – Workflow export

---

## 📂 Project Structure

```id="d82k19"
restaurant-ai-bot/
│── workflows/
│    └── restaurant-order.json
│── README.md
```

---

## ⚙️ How It Works

1. User starts chat
2. Bot shows menu
3. User selects items
4. Bot asks for quantity
5. Collects delivery details
6. Shows final bill
7. Confirms order

---

## 🍔 Sample Menu (Customizable)

* Pizza 🍕
* Burger 🍔
* Pasta 🍝
* Cold Drinks 🥤

---

## ⚙️ Setup Instructions

### 1️⃣ Import Workflow

* Open n8n
* Click **Import**
* Upload `restaurant-order.json`

---

### 2️⃣ Configure Credentials

* Add:

  * Telegram Bot Token
  * WhatsApp API (optional)

⚠️ Make sure credentials are properly set before activation.

---

### 3️⃣ Activate Workflow

* Turn ON workflow
* Start chatting with bot
* Place orders automatically

---

## 📸 Use Cases

* Restaurants 🍽️
* Cloud kitchens 👨‍🍳
* Food delivery startups 🚀
* Cafes ☕

---

## 🔥 Example Conversation

**User:** I want pizza
**Bot:** Which pizza would you like? 🍕
**User:** Margherita, 2
**Bot:** Please share your address 📍
**User:** Delhi, India
**Bot:** ✅ Order confirmed! Total: ₹500

---

## ⚠️ Important Notes

* ❌ Do not upload API keys
* 🔒 Keep credentials secure
* 🧠 Customize menu inside workflow

---

## 🌟 Future Enhancements

* 🧾 Payment integration (UPI / Stripe)
* 📦 Real-time order tracking
* 📊 Admin dashboard
* 🧠 AI-based recommendations

---

## 🤝 Contributing

Pull requests are welcome!
Feel free to improve this workflow.

---

## 📜 License

MIT License

---

## 💡 Author

Built with ❤️ using n8n

---

⭐ Star this repo if you like the project!
