# 💬 Java Chat Application

A simple real-time chat application built with **Java Swing** and **Java Sockets**. Two users can chat with each other on the same machine through a WhatsApp-inspired GUI.

---

## 📸 Features

- Real-time messaging between Server (Person 1) and Client (Person 2)
- Clean WhatsApp-style chat UI built with Java Swing
- Timestamps on each message
- Profile pictures and icons in the chat header

---

## 🛠️ Technologies Used

- Java (JDK 8 or above)
- Java Swing (GUI)
- Java Sockets (Networking)

---

## 📁 Project Structure

```
ChatApp-Java/
├── src/
│   ├── chatting/
│   │   └── application/
│   │       ├── Server.java      # Person 1's chat window (Server)
│   │       └── Client.java      # Person 2's chat window (Client)
│   └── icons/                   # Images used in the UI
│       ├── img1.png
│       ├── img2.png
│       ├── logo.png
│       └── ...
├── .gitignore
└── README.md
```

---

## ▶️ How to Run

### Prerequisites
- Java JDK 8 or higher installed
- A terminal / command prompt

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/your-username/ChatApp-Java.git
cd ChatApp-Java
```

**2. Compile the source files**
```bash
cd src
javac -d . chatting/application/Server.java chatting/application/Client.java
```

**3. Run the Server** (open Terminal 1)
```bash
java chatting.application.Server
```

**4. Run the Client** (open Terminal 2)
```bash
java chatting.application.Client
```

> Both windows will open. Type a message in one and it will appear in the other!

---

## 📌 Notes

- The server listens on **port 6001** by default.
- Both Server and Client must run on the **same machine** for this setup.
- Make sure to start the **Server before the Client**.

---

## 👨‍💻 Author

Your Name — https://github.com/shadabsaiyed
