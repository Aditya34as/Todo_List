# To-Do List App

A simple and intuitive to-do list web application to help you manage your daily tasks efficiently.

## Features

-  **Add Tasks** - Easily add new tasks with a single click
-  **Mark Complete** - Click on a task to mark it as complete (with visual feedback)
-  **Delete Tasks** - Remove tasks you no longer need using the × button
-  **Persistent Storage** - Tasks are automatically saved to your browser's local storage, so they persist even after closing the page
-  **Clean UI** - User-friendly interface with a simple and minimalist design

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge, etc.)
- No installation required!

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Aditya34as/Todo_List.git
   ```

2. Navigate to the project folder:
   ```bash
   cd Todo_List
   ```

3. Open `index.html` in your web browser:
   - Double-click the `index.html` file, or
   - Right-click and select "Open with" → Your preferred browser

## How to Use

1. **Add a Task:**
   - Type your task in the input field
   - Click the "Add" button or press Enter
   - Your task will appear in the list

2. **Mark a Task as Complete:**
   - Click on any task in the list
   - The task will be marked with a checkmark

3. **Delete a Task:**
   - Click the × button next to a task
   - The task will be removed from your list

4. **Your tasks are automatically saved** to your browser's local storage!

## Project Structure

```
Todo_List/
├── index.html      # Main HTML file with the app structure
├── script.js       # JavaScript for app functionality
├── style.css       # CSS for styling
├── images/         # Folder containing icons and images
└── README.md       # This file
```

## Technologies Used

- **HTML5** - Markup structure
- **CSS3** - Styling and layout
- **JavaScript (ES5)** - App functionality and local storage management
- **Local Storage API** - For persisting tasks

## Features in Detail

### Local Storage
All your tasks are saved automatically to your browser's local storage. This means:
- Your tasks will remain even if you close the browser
- Each browser has its own separate task list
- Clearing browser data will clear your tasks

### Event Handling
The app uses event listeners to handle:
- Adding new tasks on button click
- Marking tasks as complete/incomplete on click
- Deleting tasks with the × button

## Contributing

Feel free to fork this project and submit pull requests for any improvements!

## License

This project is open source and available for personal and educational use.

## Author

**Aditya34as**

---

Enjoy managing your tasks! 📝
