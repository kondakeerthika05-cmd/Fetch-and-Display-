Step 1: Create Vite + React App (if not already created)
npm create vite@latest user-data-app
cd user-data-app
npm install
npm run dev

✅ Step 2: Create UserData.jsx Component

📁 src/UserData.jsx

import { useEffect, useState } from "react";

function UserData() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users/1")
      .then((res) => res.json())
      .then((data) => {
        setUser(data);
        setLoading(false);
      })
      .catch((error) => {
        console.error(error);
        setLoading(false);
      });
  }, []);

  if (loading) {
    return <h3>Loading...</h3>;
  }

  return (
    <div>
      <h2>User Data</h2>
      <p><strong>Name:</strong> {user.name}</p>
      <p><strong>Email:</strong> {user.email}</p>
      <p><strong>Phone:</strong> {user.phone}</p>
    </div>
  );
}

export default UserData;

✅ Step 3: Import & Render in App.jsx

📁 src/App.jsx

import UserData from "./UserData";

function App() {
  return (
    <div>
      <UserData />
    </div>
  );
}

export default App;

✅ Step 4: Run the App
npm run dev


You will see:

Loading... while fetching

Then User name, Email, Phone displayed

✅ Step 5: Push to GitHub
git init
git add .
git commit -m "Fetch and display user data using useEffect"
git branch -M main
git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin main
