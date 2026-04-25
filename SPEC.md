# Todo App Specification

## 1. Project Overview
- **Project Name**: Todo App
- **Type**: Full-stack web application (React + Express)
- **Core Functionality**: A task management app with create, read, update, delete operations persisted on backend
- **Target Users**: General users who want to manage their tasks

## 2. Technology Stack
- **Frontend**: React (Vite) + CSS (custom modern styling)
- **Backend**: Express.js (Node.js)
- **Database**: In-memory (JSON file) storage for simplicity

## 3. UI/UX Specification

### Layout Structure
- Single-page app with centered card container
- Header with app title
- Input section for adding new todos
- List section displaying all todos
- Responsive (mobile-first)

### Visual Design
- **Color Palette**:
  - Background: `#f0f2f5` (light gray)
  - Card/Container: `#ffffff` (white)
  - Primary accent: `#6366f1` (indigo)
  - Text primary: `#1f2937` (dark gray)
  - Text secondary: `#6b7280` (medium gray)
  - Success/completed: `#10b981` (emerald)
  - Delete/danger: `#ef4444` (red)
- **Typography**:
  - Font: System UI / sans-serif
  - Headings: 24px bold
  - Body: 16px regular
- **Spacing**: 16px base unit
- **Effects**:
  - Card shadow: `0 4px 6px -1px rgba(0,0,0,0.1)`
  - Smooth transitions: 200ms ease
  - Hover effects on buttons and items

### Components
1. **Header**: App title with icon
2. **AddTodo Input**:
   - Text input field
   - Add button
   - Clear input after add
3. **TodoItem**:
   - Checkbox for completion status
   - Todo text (strikethrough when complete)
   - Delete button (appears on hover)
   - Smooth animations
4. **Empty State**: Message when no todos exist

## 4. Functionality Specification

### API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/todos` | Get all todos |
| POST | `/api/todos` | Create new todo |
| PUT | `/api/todos/:id` | Update todo (toggle complete, edit text) |
| DELETE | `/api/todos/:id` | Delete todo |

### Data Model
```json
{
  "id": "string (uuid)",
  "text": "string",
  "completed": "boolean",
  "createdAt": "string (ISO date)"
}
```

### Features
- Add new todo via input
- Mark todo as complete/incomplete
- Delete individual todo
- Persist data on server restart

## 5. Acceptance Criteria
- [ ] App loads without errors
- [ ] Can add a new todo
- [ ] Can mark todo as complete (visual feedback)
- [ ] Can delete a todo
- [ ] Todos persist after page refresh
- [ ] Backend saves data to file
- [ ] Nice modern UI with smooth interactions