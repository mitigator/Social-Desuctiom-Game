# 🎮 Social Deduction Party Game

A real-time multiplayer social deduction game featuring multiple game modes, private rooms, and competitive leaderboards. Challenge your friends or play with strangers in this engaging party game that tests your deduction skills and ability to blend in!

## 🌟 **Features**

### 🎯 **Four Unique Game Modes**

- **Hidden Word Mode**: Everyone gets a secret word except the imposter who must guess and blend in
- **Odd Question Mode**: One player receives a different question while pretending they have the same one
- **Truth & Bluff Mode**: One player must lie while others tell the truth
- **Emoji Only Mode**: Communicate using only emojis to give clues about your word

### 🏆 **Competitive Features**

- **XP & Leveling System**: Earn experience points for wins and good gameplay
- **Global Leaderboards**: Compete with players worldwide
- **Weekly Rankings**: Fresh competition every week
- **Achievement System**: Unlock badges and rewards

### 👥 **Social Features**

- **Private Rooms**: Create custom rooms with 6-digit codes
- **Friend System**: Add friends and play together
- **Party Mode**: Create persistent groups
- **Public Lobbies**: Join random games with other players

### ⚡ **Real-time Gameplay**

- **Live Updates**: Real-time game state synchronization
- **Round Timers**: Configurable countdown timers for each phase
- **Host Controls**: Kick players, restart rounds, manage rooms
- **Wild Cards**: Chaos mode with special rules and variations

### 🎨 **Customization**

- **Custom Word Sets**: Create and share your own word collections
- **Custom Questions**: Add personalized question prompts
- **Room Settings**: Adjust timers, player limits, and game rules
- **Profile Themes**: Unlock cosmetic rewards

---

## 🛠️ **Technology Stack**

### **Backend (Go)**

| Technology                                              | Purpose                   | Version |
| ------------------------------------------------------- | ------------------------- | ------- |
| [Go](https://golang.org/)                               | Primary backend language  | 1.21+   |
| [Fiber](https://gofiber.io/)                            | Fast HTTP web framework   | v2      |
| [GORM](https://gorm.io/)                                | Object-relational mapping | Latest  |
| [MySQL](https://www.mysql.com/)                         | Primary database          | 8.0+    |
| [Redis](https://redis.io/)                              | Caching & real-time data  | 7.0+    |
| [WebSocket](https://github.com/gofiber/websocket)       | Real-time communication   | v2      |
| [JWT](https://github.com/golang-jwt/jwt)                | Authentication tokens     | v5      |
| [Bcrypt](https://pkg.go.dev/golang.org/x/crypto/bcrypt) | Password hashing          | Latest  |

### **Frontend (React + TypeScript)**

| Technology                                      | Purpose                     | Version |
| ----------------------------------------------- | --------------------------- | ------- |
| [React](https://reactjs.org/)                   | Frontend framework          | 18+     |
| [TypeScript](https://www.typescriptlang.org/)   | Type-safe JavaScript        | 5.0+    |
| [Vite](https://vitejs.dev/)                     | Build tool & dev server     | Latest  |
| [Tailwind CSS](https://tailwindcss.com/)        | Utility-first CSS framework | Latest  |
| [Zustand](https://zustand-demo.pmnd.rs/)        | State management            | Latest  |
| [React Router](https://reactrouter.com/)        | Client-side routing         | v6      |
| [Socket.IO](https://socket.io/)                 | Real-time communication     | Latest  |
| [React Hook Form](https://react-hook-form.com/) | Form handling               | Latest  |
| [Zod](https://zod.dev/)                         | Schema validation           | Latest  |

### **Development & Deployment**

| Technology                                         | Purpose                       |
| -------------------------------------------------- | ----------------------------- |
| [Docker](https://www.docker.com/)                  | Containerization              |
| [Docker Compose](https://docs.docker.com/compose/) | Local development environment |
| [ESLint](https://eslint.org/)                      | Code linting                  |
| [Prettier](https://prettier.io/)                   | Code formatting               |
| [Vitest](https://vitest.dev/)                      | Testing framework             |

---

## 🚀 **Quick Start**

### **Prerequisites**

- [Go](https://golang.org/dl/) 1.21 or higher
- [Node.js](https://nodejs.org/) 18 or higher
- [MySQL](https://www.mysql.com/) 8.0 or higher
- [Redis](https://redis.io/) 7.0 or higher
- [Git](https://git-scm.com/)

### **1. Clone the Repository**

```bash
git clone https://github.com/mitigator/social-deduction-game.git
cd social-deduction-game
```

### **2. Backend Setup**

```bash
cd backend

# Install Go dependencies
go mod download

# Copy environment variables
cp .env.example .env
# Edit .env with your database credentials

# Start infrastructure (MySQL + Redis)
docker-compose up -d

# Run database migrations
make migrate

# Start the backend server
make dev
```

### **3. Frontend Setup**

```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

### **4. Access the Application**

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8080/api
- **WebSocket**: ws://localhost:8080/ws

---

## 📁 **Project Structure**

```
social-deduction-game/
├── backend/                    # Go backend application
│   ├── cmd/server/            # Application entry point
│   ├── internal/              # Private application code
│   │   ├── config/           # Configuration management
│   │   ├── database/         # Database connections
│   │   ├── handlers/         # HTTP & WebSocket handlers
│   │   ├── middleware/       # Custom middleware
│   │   ├── models/           # Data models
│   │   ├── services/         # Business logic
│   │   └── utils/            # Utility functions
│   ├── migrations/           # Database migrations
│   ├── docker-compose.yml    # Local development setup
│   ├── .env                  # Environment variables
│   └── go.mod               # Go module definition
├── frontend/                  # React frontend application
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── pages/            # Route pages
│   │   ├── hooks/            # Custom React hooks
│   │   ├── store/            # State management
│   │   ├── services/         # API & socket services
│   │   ├── types/            # TypeScript definitions
│   │   └── utils/            # Utility functions
│   ├── public/               # Static assets
│   ├── package.json          # Node.js dependencies
│   └── vite.config.ts        # Vite configuration
└── README.md                 # This file
```

---

## 🔧 **Development**

### **Backend Commands**

```bash
# Start development server
make dev

# Build for production
make build

# Run tests
make test

# Start infrastructure
make docker-up

# Stop infrastructure
make docker-down

# Run migrations
make migrate
```

### **Frontend Commands**

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Run tests
npm run test

# Lint code
npm run lint

# Format code
npm run format

# Type check
npm run type-check
```

---

## 🧪 **Testing**

### **Backend Testing**

```bash
cd backend
go test ./...
```

### **Frontend Testing**

```bash
cd frontend
npm run test
```

### **End-to-End Testing**

```bash
# Start both backend and frontend
# Run integration tests
npm run test:e2e
```

---

## 🐳 **Docker Deployment**

### **Development Environment**

```bash
# Start MySQL and Redis
docker-compose up -d

# View logs
docker-compose logs -f
```

### **Production Deployment**

```bash
# Build and start all services
docker-compose -f docker-compose.prod.yml up -d
```

---

## 📊 **API Documentation**

### **Authentication Endpoints**

- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user

### **Game Endpoints**

- `POST /api/game/room` - Create new room
- `GET /api/game/room/:code` - Join room by code
- `GET /api/game/rooms` - List public rooms
- `PUT /api/game/room/:code/settings` - Update room settings

### **WebSocket Events**

- `player_join` - Player joins room
- `player_leave` - Player leaves room
- `game_start` - Game begins
- `game_state_update` - Real-time game state
- `player_action` - Player makes a move
- `vote_update` - Voting phase updates
- `round_end` - Round completion

---

## 🔒 **Environment Variables**

### **Backend (.env)**

```env
# Server Configuration
PORT=8080
APP_ENV=development

# Database
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=social_deduction_game

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0

# JWT
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=24h

# CORS
FRONTEND_URL=http://localhost:5173
```

---

## 🤝 **Contributing**

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit your changes**: `git commit -m 'Add some amazing feature'`
4. **Push to the branch**: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

### **Development Guidelines**

- Follow the existing code style
- Write tests for new features
- Update documentation as needed
- Use conventional commit messages
- Ensure all tests pass before submitting

---

## 📝 **License**

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 **Acknowledgments**

- [Fiber](https://gofiber.io/) for the excellent Go web framework
- [React](https://reactjs.org/) for the powerful frontend library
- [Tailwind CSS](https://tailwindcss.com/) for beautiful styling utilities
- [Socket.IO](https://socket.io/) for seamless real-time communication
- The open-source community for amazing tools and libraries

---

## 📞 **Support**

- **Issues**: [GitHub Issues](https://github.com/yourusername/social-deduction-game/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/social-deduction-game/discussions)
- **Email**: support@yourgame.com

---

## 🗺️ **Roadmap**

### **Version 1.0** ✅

- [x] Four core game modes
- [x] Real-time multiplayer
- [x] User authentication
- [x] Private rooms

### **Version 1.1** 🚧

- [ ] Friend system
- [ ] Leaderboards
- [ ] Custom word sets
- [ ] Mobile app

### **Version 2.0** 📋

- [ ] Tournament mode
- [ ] Spectator mode
- [ ] Voice chat integration
- [ ] Advanced analytics

---

**Built with ❤️ by [Shubham Mishra](https://github.com/mitigator)**
