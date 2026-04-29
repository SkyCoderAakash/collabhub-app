# CollabHub - Technical Assessment Submission

**Candidate:** Aakash  
**Role:** Technical Team Lead (MERN)  
**Date:** April 2026

---

## 📋 Executive Summary

CollabHub is a real-time collaboration platform combining chat and task management within channels. The codebase contained critical bugs, architectural issues, and incomplete features. This submission addresses the core problems, fixes identified bugs, and provides a strategic roadmap for production readiness.

---

## 🐛 Bug Fixes Summary

### Known Bug 1: Chat Messages Appearing Multiple Times

**Root Cause:**
- **Server:** `io.emit('newMessage', data)` was called twice in `server/index.js`, broadcasting each message two times
- **Frontend:** Socket listeners in `useEffect` had no cleanup function, causing listeners to accumulate on every re-render
- **Frontend:** Optimistic local update (`setMessages`) combined with socket broadcast created additional duplicates for the sender

**Fix Applied:**
- Server: Removed duplicate emit, changed to single `io.to(data.channelId).emit('newMessage', data)`
- Frontend: Added cleanup function with `socket.off()` in useEffect return
- Frontend: Removed optimistic local state update in `sendMessage` - socket broadcast handles it

**Files Changed:**
- `server/index.js` - Socket event handlers
- `client/src/pages/ChannelDetail.jsx` - Message handling logic

---

### Known Bug 2: Task Status Updates Not Reflecting in UI

**Root Cause:**
- `updateTaskStatus()` only called the API endpoint without updating local state
- Users had to refresh the page to see status changes

**Fix Applied:**
- Implemented optimistic UI update: state changes instantly, API call happens in background
- Added rollback mechanism if API fails
- Added socket emit to notify other channel members of task changes

**Files Changed:**
- `client/src/pages/ChannelDetail.jsx` - Task management functions
- `server/routes/tasks.js` - Added `populate('assignedUser')` for proper user display

---

### Hidden Bug: Channel Member Duplication

**Root Cause:**
- `Layout.jsx` calls `POST /api/channels/join/:id` on EVERY channel click
- Server route `channels/join/:id` has no duplicate check before pushing member to array
- Each click adds the user again, creating duplicate entries in the members array
- Example observed: 2 users resulted in 7 member entries in a single channel

**Status:** ⚠️ Identified & Partially Fixed

**Fix Applied (Frontend):**
- Modified `handleChannelClick` to check if user is already a member before calling join API
- Already members navigate directly without API call
- New members trigger join API on first entry only

**Fix Applied (Server):**
- Added `alreadyMember` check in `POST /api/channels/join/:id` route
- Duplicate prevention at database level as safety net

**Files Modified:**
- `client/src/components/Layout.jsx` - Conditional join logic (Pending)
- `server/routes/channels.js` - Duplicate prevention check

---

## 🔍 Code Review - Top 3 Critical Issues

### Issue 1: Socket Listener Memory Leak (Critical)
**Category:** Code Quality / Performance

| Aspect | Finding |
|--------|---------|
| Problem | No cleanup function in `useEffect` for socket listeners |
| Impact | Memory leaks, message duplication, degraded performance over time |
| Fix | Added named handler functions with `socket.off()` in cleanup return |

---

### Issue 2: Infinite API Loop in Layout Component (Critical)
**Category:** Code Quality / Performance

| Aspect | Finding |
|--------|---------|
| Problem | `useEffect` depends on `[channels]` and calls `fetchChannels` which updates `channels` |
| Impact | Hundreds of unnecessary API calls, browser resource drain |
| Fix | Changed dependency array to `[]` for mount-only execution |

---

### Issue 3: No Channel Isolation in Real-Time Communication (Critical)
**Category:** Architecture / Scalability

| Aspect | Finding |
|--------|---------|
| Problem | Server used `io.emit()` globally instead of `io.to(room).emit()` |
| Impact | Messages leaked across all channels regardless of user membership |
| Fix | Implemented `socket.join(channelId)` and channel-scoped broadcasting |

---

## 🏗️ Architectural Issues Identified

| Issue | Description | Priority |
|-------|-------------|----------|
| No separation of concerns | API calls, socket logic, and UI mixed in components | High |
| No reusable hooks | Duplicate logic across components | High |
| No centralized state | Data fetched independently, causing inconsistencies | Medium |
| Global socket variable | `let socket = io()` at module level, no lifecycle management | Medium |
| Inconsistent API responses | Some endpoints wrap data, others return arrays directly | Medium |
| No error boundaries | Crashes take down entire UI | Medium |
| Missing data validation | No sanitization on frontend or backend | High |
| Hardcoded values | API URLs, secrets scattered across codebase | Low |

---

## 🔧 Refactoring Plan

### Proposed Project Structure

```
client/
├── src/
│ ├── api/ # Axios instance + API functions
│ │ ├── axios.js # Base config with interceptors
│ │ ├── auth.js
│ │ ├── channels.js
│ │ ├── messages.js
│ │ └── tasks.js
│ ├── components/ # Reusable UI components
│ │ ├── common/ # Input, Button, Modal
│ │ ├── chat/ # MessageBubble, ChatInput
│ │ └── tasks/ # TaskCard, TaskForm
│ ├── hooks/ # Custom hooks
│ │ ├── useSocket.js
│ │ ├── useMessages.js
│ │ └── useTasks.js
│ ├── context/ # React Context
│ │ ├── AuthContext.jsx
│ │ └── ChannelContext.jsx
│ ├── constants/ # URL, config constants
│ ├── utils/ # Helper functions
│ └── pages/

server/
├── src/
│   ├── config/
│   │   ├── db.js              # MongoDB connection
│   │   ├── socket.js          # Socket.io setup & event handlers
│   │   └── constants.js       # JWT secret, ports, CORS options
│   │
│   ├── middleware/
│   │   ├── auth.js            # JWT verification
│   │   ├── validate.js        # Request validation (Joi/Zod)
│   │   ├── errorHandler.js    # Global error handler
│   │   └── rateLimiter.js     # Rate limiting
│   │
│   ├── models/
│   │   ├── User.js
│   │   ├── Channel.js
│   │   ├── Message.js
│   │   └── Task.js
│   │
│   ├── routes/
│   │   ├── index.js           # Route aggregator
│   │   ├── auth.routes.js
│   │   ├── channel.routes.js
│   │   ├── message.routes.js
│   │   └── task.routes.js
│   │
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── channel.controller.js
│   │   ├── message.controller.js
│   │   └── task.controller.js
│   │
│   ├── services/
│   │   ├── auth.service.js    # Business logic
│   │   ├── channel.service.js
│   │   ├── message.service.js
│   │   └── task.service.js
│   │
│   ├── socket/
│   │   ├── index.js           # Socket initialization
│   │   ├── channelHandlers.js # joinChannel, leaveChannel
│   │   ├── messageHandlers.js # sendMessage
│   │   └── taskHandlers.js    # taskUpdated
│   │
│   └── utils/
│       ├── response.js        # Standardized API response format
│       ├── logger.js          # Winston/Pino logger
│       └── helpers.js         # Common utilities
│
├── index.js                   # Entry point
├── .env
└── package.json
```
---
### Priority Restoration Roadmap

**Phase 1 - Stabilize (Immediate):**
- Add error boundaries
- Implement input validation on both ends
- Create API utility bucket with token management
- Extract constants to dedicated file

**Phase 2 - Modularize (Short-term):**
- Create reusable common components (Input, Select, Button)
- Extract custom hooks for socket, messages, tasks
- Introduce AuthContext to replace localStorage direct access
- Standardize all API response formats

**Phase 3 - Optimize (Medium-term):**
- Implement Tailwind CSS for consistent styling
- Add task filtering (by assignee, status)
- Consolidate multi-state patterns into single form state objects
- Add proper TypeScript types

**Phase 4 - Scale (Long-term):**
- Role-based access control
- File sharing capabilities
- Advanced search and filtering

---

## 📊 Additional Improvements Identified

| Area | Current State | Recommendation |
|------|---------------|----------------|
| **Error Handling** | No error boundaries | Add React Error Boundary component |
| **Validation** | None on frontend/backend | Add Joi/Zod on backend, form validation on frontend |
| **State Management** | Multiple `useState` per form | Consolidate to single form object state |
| **Styling** | Inline styles throughout | Utilize existing Tailwind CSS classes |
| **API Layer** | Repeated axios calls with headers | Create centralized API bucket with default config |
| **Task Listing** | Basic list without filters | Add status filter and assignee filter |
| **Constants** | Hardcoded URLs in components | Move to `constants.js` file |
| **Component Reusability** | No shared input components | Create common Input, Select, Button components |

---

## 📅 Execution Plan (2 Developers, 3 Weeks)

| Week | Developer 1 (Backend/Infra) | Developer 2 (Frontend/UX) |
|------|---------------------------|--------------------------|
| **Week 1** | Input validation, API standardization, sanitization | Error boundaries, constants file, API bucket setup |
| **Week 2** | Task filtering endpoints, member deduplication fix | Reusable components, Tailwind migration, form consolidation |
| **Week 3** | Redis pub-sub POC, RBAC foundation | Custom hooks, context implementation, task filter UI |

### Milestones
- **End of Week 1:** Stable build with validation and error handling
- **End of Week 2:** Modular codebase with reusable components
- **End of Week 3:** Scalable architecture ready for feature expansion

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 (Vite), Tailwind CSS, Material UI |
| Backend | Node.js, Express.js |
| Database | MongoDB (Atlas) |
| Real-time | Socket.io |
| Auth | JWT (jsonwebtoken + bcryptjs) |

---

## 💡 My Suggestion

**Technical Leadership Note:** If leading this project from day one, I would strongly recommend **TypeScript** over JavaScript. TypeScript catches bugs at compile time that otherwise surface at runtime — several issues found in this codebase (incorrect API response handling, missing null checks, duplicate listeners) would have been prevented entirely. It also serves as self-documenting code and enables safer refactoring as the team scales.

---

## 🚀 Getting Started

```bash
# Install dependencies
npm run install:all

# Start backend (Terminal 1)
cd server && npm run dev

# Start frontend (Terminal 2)
cd client && npm run dev
