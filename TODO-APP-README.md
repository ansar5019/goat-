📝 Todo List Application
=========================

A modern, feature-rich todo list application with **Local Storage** functionality. Your tasks are automatically saved and persist across browser sessions!

## ✨ Features

✅ **Add Tasks** - Simple input to create new todos
✅ **Local Storage** - All data persists in your browser
✅ **Filter Tasks** - View All, Active, or Completed tasks
✅ **Complete/Uncomplete** - Check off finished tasks
✅ **Delete Tasks** - Remove individual tasks
✅ **Statistics** - Real-time count of total, completed, and remaining tasks
✅ **Clear Actions** - Remove completed tasks or clear everything
✅ **Responsive Design** - Works on desktop, tablet, and mobile
✅ **Beautiful UI** - Modern gradients, animations, and smooth transitions
✅ **Priority Badges** - High, Medium, Low priority indicators
✅ **Date Tracking** - See when each task was created

## 🚀 Quick Start

### Option 1: Open in Browser
Simply open `index.html` directly in your web browser.

### Option 2: Use a Local Server
```bash
# Using Python 3
python -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js (http-server)
npx http-server
```
Then navigate to `http://localhost:8000`

## 📂 File Structure

```
├── index.html       # Main HTML file with structure
├── styles.css       # Complete styling and animations
├── script.js        # JavaScript logic with Local Storage
└── README.md        # This file
```

## 🎯 How to Use

1. **Add a Task**
   - Type in the input field
   - Press Enter or click "Add Task"

2. **Manage Tasks**
   - Check the checkbox to mark as complete
   - Click the trash icon (🗑️) to delete
   - Tasks show creation date and priority badge

3. **Filter Tasks**
   - Click "All" to see all tasks
   - Click "Active" to see uncompleted tasks
   - Click "Completed" to see finished tasks

4. **View Statistics**
   - Total Tasks: Count of all tasks
   - Completed: Number of finished tasks
   - Remaining: Tasks still to do

5. **Clear Tasks**
   - "Clear Completed" - Removes all finished tasks
   - "Clear All" - Removes all tasks (confirms first)

## 💾 Local Storage

Your todos are automatically saved to your browser's Local Storage under the key `todos`. This means:

- ✅ Tasks persist after closing the browser
- ✅ Tasks persist after refreshing the page
- ✅ Each browser/device has its own todo list
- ✅ Clearing browser cache will delete the todos

### View Your Saved Data

Open the browser console and run:
```javascript
JSON.parse(localStorage.getItem('todos'))
```

### Export Your Todos

```javascript
console.save = function(data, filename) {
    if(!data) {
        console.error('No data');
        return;
    }
    if(!filename) filename = 'console.json'
    let dataStr = JSON.stringify(data, undefined, 4)
    let dataBlob = new Blob([dataStr], {type: 'application/json'})
    let url = URL.createObjectURL(dataBlob)
    let link = document.createElement('a')
    link.href = url
    link.download = filename
    link.click()
}

console.save(JSON.parse(localStorage.getItem('todos')), 'my-todos.json')
```

## 🎨 Customization

### Change Colors
Edit the gradient in `styles.css`:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Change Primary Color
Replace `#667eea` with your color throughout the CSS file.

### Add More Priorities
Edit the priority badge styles in `styles.css`:
```css
.priority-custom {
    background: #your-color;
    color: #your-text-color;
}
```

### Change Local Storage Key
In `script.js`, modify:
```javascript
const STORAGE_KEY = 'your-key-name';
```

## 🌐 Deploy

You can deploy this app for free:

### Vercel
```bash
npm install -g vercel
vercel
```

### Netlify
Drag and drop the folder directly to Netlify

### GitHub Pages
1. Create a repository named `username.github.io`
2. Upload these files
3. Access at `https://username.github.io`

### Firebase Hosting
```bash
npm install -g firebase-tools
firebase login
firebase init
firebase deploy
```

## 🔧 Technical Details

### Technologies Used
- **HTML5** - Semantic structure
- **CSS3** - Modern styling, flexbox, gradients, animations
- **Vanilla JavaScript** - No dependencies!
- **Local Storage API** - Data persistence

### Browser Compatibility
- ✅ Chrome/Edge (Latest)
- ✅ Firefox (Latest)
- ✅ Safari (Latest)
- ✅ Opera (Latest)
- ⚠️ IE11 (Limited support)

## 📊 Data Structure

Each todo is stored as an object:
```javascript
{
    id: 1622755200000,           // Unique timestamp
    text: "Buy groceries",        // Task description
    completed: false,             // Completion status
    priority: "medium",           // Priority level
    createdAt: "5/22/2026"       // Creation date
}
```

## 💡 Tips & Tricks

- Press Enter to quickly add tasks
- Use Tab to move between UI elements
- Click multiple times on filter buttons to toggle views
- Tasks update statistics in real-time
- All dates use your browser's locale format

## 🐛 Troubleshooting

### Tasks not saving?
- Check if Local Storage is enabled in browser settings
- Clear browser cache and refresh
- Check browser console for errors (F12)

### Tasks disappeared?
- Check if you cleared browser data/cache
- Use Dev Tools → Application → Local Storage to verify

### Styles look broken?
- Hard refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
- Clear browser cache
- Check if CSS file is in same directory

## 📝 License

This project is open source and free to use!

## 🎉 Enjoy!

Start organizing your tasks today! This app is perfect for:
- Daily task management
- Project planning
- Shopping lists
- Study schedules
- Anything you need to track!

---

**Made with ❤️ - Local Storage Todo App**
