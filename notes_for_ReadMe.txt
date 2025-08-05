✅ Step 1: Create the React App
Open VS Code terminal and run:

bash
Copy
Edit
npx create-react-app portfolio
cd portfolio
npm start
This creates your project and launches it on http://localhost:3000.

✅ Step 2: Clean Up Default Files
In the src/ folder:

🔹 Delete:
App.test.js

logo.svg

reportWebVitals.js

setupTests.js

🔹 Clean App.js:
jsx
Copy
Edit
// src/App.js
import React from 'react';
import './App.css';
import Navbar from './components/Navbar';
import Home from './pages/Home';

function App() {
  return (
    <>
      <Navbar />
      <Home />
    </>
  );
}

export default App;
✅ Step 3: Set Up Folder Structure
In src/, create two folders:

css
Copy
Edit
src/
├── components/
│   └── Navbar.jsx
├── pages/
│   ├── Home.jsx
│   ├── About.jsx
│   ├── Projects.jsx
│   ├── Skills.jsx
│   └── Contact.jsx
✅ Step 4: Add React Router
In the terminal:

bash
Copy
Edit
npm install react-router-dom
Then update App.js:

jsx
Copy
Edit
// src/App.js
import React from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import './App.css';

import Navbar from './components/Navbar';
import Home from './pages/Home';
import About from './pages/About';
import Projects from './pages/Projects';
import Skills from './pages/Skills';
import Contact from './pages/Contact';

function App() {
  return (
    <Router>
      <Navbar />
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/projects" element={<Projects />} />
        <Route path="/skills" element={<Skills />} />
        <Route path="/contact" element={<Contact />} />
      </Routes>
    </Router>
  );
}

export default App;
✅ Step 5: Basic Navbar Component
jsx
Copy
Edit
// src/components/Navbar.jsx
import React from 'react';
import { Link } from 'react-router-dom';
import './Navbar.css'; // create this file for styling

function Navbar() {
  return (
    <nav className="navbar">
      <h2 className="logo">Summaya</h2>
      <ul className="nav-links">
        <li><Link to="/">Home</Link></li>
        <li><Link to="/about">About</Link></li>
        <li><Link to="/projects">Projects</Link></li>
        <li><Link to="/skills">Skills</Link></li>
        <li><Link to="/contact">Contact</Link></li>
      </ul>
    </nav>
  );
}

export default Navbar;
✅ Step 6: Add Simple Page Templates
Example:

jsx
Copy
Edit
// src/pages/Home.jsx
import React from 'react';

function Home() {
  return (
    <div className="page">
      <h1>Welcome to My Portfolio</h1>
      <p>Hi, I'm Summaya — future GenAI Engineer 🚀</p>
    </div>
  );
}

export default Home;
Repeat similarly for About, Projects, etc.

✅ Step 7: Style with CSS
Edit App.css or create specific component CSS files like Navbar.css.

