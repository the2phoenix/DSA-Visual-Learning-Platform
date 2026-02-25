# DSA Visual Learning Platform 🧠

An interactive visual learning platform designed to help users understand Data Structures and Algorithms (DSA) through step-by-step animations and visualizations.

## 🚀 Live Demo

[https://dsa-visual-learning-platform.vercel.app/]

## 📖 Overview

The **DSA Visual Learning Platform** is a web-based educational tool built to demystify complex data structures and algorithms. By providing interactive, real-time visualizations alongside pseudocode and complexity analysis, it serves as a comprehensive resource for students, educators, and developers.

## ✨ Features

- **Interactive Visualizations:** Watch algorithms come to life with colorful, step-by-step animations on an HTML5 Canvas.
- **Multiple Topics Supported:**
  - **Data Structures:** Stack, Queue, Linked List, Binary Search Tree (BST), and Graph.
  - **Sorting Algorithms:** Bubble Sort, Selection Sort, Merge Sort, and Quick Sort.
  - **Searching Algorithms:** Linear Search and Binary Search.
- **Speed Control & Step Mode:** Adjust the animation speed or step through the execution manually for better comprehension.
- **Real-time Pseudocode:** Follow along with the code execution. The current line of pseudocode is highlighted as the animation plays.
- **Complexity Analysis:** View the time and space complexity for various operations dynamically based on the selected topic.
- **Responsive Design:** A sleek, modern user interface that works on different screen sizes.

## 🛠️ Technology Stack

- **HTML5:** Semantic markup and layout structure.
- **CSS3:** Custom styling, UI themes, and responsive design.
- **JavaScript (ES6+):** Core logic, algorithmic implementations, and event handling.
- **HTML Canvas API:** Used for drawing, handling states, and animating visualizations frames.

## 📂 Project Structure

```text
DSA-Visual-Learning-Platform/
├── index.html           # Main application layout and UI structure
├── styles.css           # Custom styles, themes, and animations
├── js/
│   ├── app.js           # Main UI controller and event listeners
│   ├── engine.js        # Core visualization and rendering engine
│   ├── algo/            # Sorting and Searching Algorithms
│   │   ├── binarySearch.js
│   │   ├── bubbleSort.js
│   │   ├── linearSearch.js
│   │   ├── mergeSort.js
│   │   ├── quickSort.js
│   │   └── selectionSort.js
│   └── ds/              # Data Structures
│       ├── graph.js
│       ├── linkedlist.js
│       ├── queue.js
│       ├── stack.js
│       └── tree.js
```

## 💻 Getting Started

### Prerequisites

You need a modern web browser to run the application. No build step or backend server is required.

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/the2phoenix/DSA-Visual-Learning-Platform.git
   ```
2. Navigate to the project directory:
   ```bash
   cd DSA-Visual-Learning-Platform
   ```
3. Open `index.html` in your favorite web browser.
   - Alternatively, you can use a local web server (like Live Server in VS Code) for a better development workflow.

## 🕹️ How to Use

1. **Select a Topic:** Use the left sidebar to pick a Data Structure, Sorting Algorithm, or Searching Algorithm.
2. **Input Data:** Enter a specific value in the input field or click the 🎲 **Random** button to generate random data points.
3. **Execute Operations:** Use the dynamic operation buttons (e.g., Push, Pop, Sort, Search) to start the visualizer.
4. **Control Playback:**
   - Adjust the speed slider to speed up or slow down the animation.
   - Check the **Step** toggle to move manually through each sequence phase by clicking ▶ **Next**.
5. **Learn:** Observe the state changes on the canvas while reading the highlighted pseudocode steps and complexity details in the bottom panels.

## 🤝 Contributing

Contributions, issues, and feature requests are highly appreciated!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

