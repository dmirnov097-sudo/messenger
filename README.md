# 💬 Messenger

A real-time messaging application built with Node.js, React, and Socket.io.

## Features

✨ **Real-time Messaging** - Send and receive messages instantly
🔐 **Secure Authentication** - JWT tokens and bcrypt hashing
👥 **Group Chats** - Create and manage group conversations
🟢 **Online Status** - See who's online in real-time
📱 **Responsive Design** - Works on all devices
⌨️ **Typing Indicators** - See when users are typing

## Tech Stack

- **Backend**: Node.js, Express, Socket.io, PostgreSQL
- **Frontend**: React 18, Socket.io Client
- **Authentication**: JWT + bcrypt
- **Database**: PostgreSQL

## Quick Start

```bash
# Clone the repository
git clone https://github.com/dmirnov097-sudo/messenger.git
cd messenger

# Backend setup
npm install
npm start

# Frontend setup (in another terminal)
cd client
npm install
npm start

# Open http://localhost:3000 in your browser
```

## Project Structure

```
messenger/
├── server.js              # Express server
├── package.json           # Backend dependencies
├── .env.example          # Environment variables template
└── client/               # React frontend
    ├── public/
    ├── src/
    │   ├── pages/        # Login, Chat pages
    │   ├── components/   # ChatList, ChatWindow, UsersList
    │   ├── styles/       # CSS files
    │   ├── App.js
    │   └── index.js
    └── package.json      # Frontend dependencies
```

## Database Setup

Create PostgreSQL database and tables:

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    status VARCHAR(50) DEFAULT 'offline',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE chats (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255),
    is_group BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE chat_members (
    id SERIAL PRIMARY KEY,
    chat_id INTEGER REFERENCES chats(id) ON DELETE CASCADE,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(chat_id, user_id)
);

CREATE TABLE messages (
    id SERIAL PRIMARY KEY,
    chat_id INTEGER REFERENCES chats(id) ON DELETE CASCADE,
    sender_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Environment Variables

Create `.env` file in the root directory:

```
PORT=5000
DATABASE_URL=postgresql://postgres@localhost/messenger_db
JWT_SECRET=your_secret_key_here
NODE_ENV=development
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Users
- `GET /api/users` - Get list of users

### Chats
- `GET /api/chats` - Get user's chats
- `POST /api/chats` - Create new chat
- `GET /api/chats/:chatId/messages` - Get chat messages

### Messages
- `POST /api/messages` - Send message

## Socket Events

- `user_join` - User joins the app
- `send_message` - Send message to chat
- `receive_message` - Receive message
- `join_chat` - Join a chat room
- `leave_chat` - Leave a chat room
- `typing` - User typing indicator
- `users_online` - List of online users

## Contributing

Feel free to fork this project and submit pull requests!

## License

MIT

## Author

👤 **dmirnov097-sudo**
- GitHub: [@dmirnov097-sudo](https://github.com/dmirnov097-sudo)

---

Built with ❤️ 
