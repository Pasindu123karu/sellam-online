# 🎮 Sellam Online

A real-time multiplayer web game inspired by the classic Sri Lankan childhood game:

## “ගැහැණු පිරිමි මල් පළතුරු”

Players join a room with friends, receive a random Sinhala letter, and quickly fill categories before time runs out!

Built with a fun, colorful, child-friendly mobile-first UI and real-time multiplayer gameplay.

---

# ✨ Features

## 👥 Multiplayer Rooms
- Create private game rooms
- Join using room code
- 2–6 players per room
- Real-time synchronization

## 🧑‍💼 Admin Controls
- Room creator becomes admin
- Start game
- Review answers
- Give marks manually
- Start next round
- End session

## 🎮 Gameplay
Players must fill these 6 categories using the given Sinhala letter:

- ගැහැණු
- පිරිමි
- මල්
- පළතුරු
- සත්තු
- ගම්

## 🔤 Sinhala Letter Generator
Random Sinhala letters generated every round:

```text
අ, ඉ, උ, එ, ඔ, ක, ග, ජ, ට, ත, ද, න, ප, බ, ම, ය, ර, ල, ව, ස, හ
```

## ⏱️ Real-Time Timer
- 90-second countdown
- Auto-submit when timer ends
- Round ends early if all players submit

## 🧠 Manual Scoring System
Admin gives:
- 10 points → correct & unique
- 5 points → duplicate answer
- 0 points → wrong or empty

## 🎤 Voice Chat
- In-room real-time voice communication
- Mic ON/OFF toggle
- Speaking indicators
- Mobile-friendly audio experience

## 📱 Mobile First UI
- Responsive design
- Cartoon-style colorful interface
- Child-friendly playful experience
- Smooth animations & confetti effects

---

# 🚀 Tech Stack

## Frontend
- React
- Tailwind CSS

## Realtime
- Firebase / Socket.IO

## Voice Communication
- WebRTC

---

# 🎨 UI Style
- Bright playful colors
- Rounded bubbly components
- Sinhala-friendly typography
- Fun avatars and animations

---

# ⚡ Future Improvements
- Public matchmaking
- Emoji reactions
- Daily challenge mode
- Player profiles
- Sinhala word validation API

---

# 🛠️ Local Development

## Install dependencies
```bash
npm install
```

## Run development server
```bash
npm run dev
```

---

# 🌐 Deployment
Hosted using Vercel.

---

# 🇱🇰 Inspired By
Classic Sri Lankan childhood paper game played among friends and classmates.

---

# 👨‍💻 Created By
Pasindu Karunarathne
