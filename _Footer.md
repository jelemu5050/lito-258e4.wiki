/* RESET */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, Helvetica, sans-serif;
}

body {
  background: #f0f2f5;
  color: #333;
}

/* NAVBAR */
.navbar {
  position: fixed;
  top: 0;
  width: 100%;
  height: 60px;
  background: #ffffff;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  border-bottom: 1px solid #ddd;
  z-index: 100;
}

.logo {
  color: #1877f2;
  font-size: 22px;
  font-weight: bold;
}

.search-box {
  width: 250px;
  padding: 8px 12px;
  border-radius: 20px;
  border: 1px solid #ccc;
  outline: none;
}

.nav-icons span {
  font-size: 20px;
  margin-left: 15px;
  cursor: pointer;
}

/* MAIN CONTAINER */
.container {
  display: grid;
  grid-template-columns: 220px 1fr 260px;
  gap: 20px;
  padding: 80px 20px 20px;
  max-width: 1200px;
  margin: auto;
}

/* SIDEBAR */
.sidebar {
  background: #ffffff;
  padding: 15px;
  border-radius: 10px;
  height: fit-content;
}

.sidebar ul {
  list-style: none;
}

.sidebar li {
  padding: 12px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 500;
}

.sidebar li:hover {
  background: #e4e6eb;
}

/* FEED */
.feed {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

/* STORIES */
.stories {
  display: flex;
  gap: 10px;
  background: #ffffff;
  padding: 15px;
  border-radius: 10px;
  overflow-x: auto;
}

.story {
  min-width: 90px;
  height: 120px;
  background: linear-gradient(135deg, #1877f2, #42b72a);
  color: #fff;
  border-radius: 12px;
  display: flex;
  align-items: flex-end;
  justify-content: center;
  padding-bottom: 10px;
  font-weight: bold;
  cursor: pointer;
}

/* POST */
.post {
  background: #ffffff;
  border-radius: 10px;
  padding-bottom: 10px;
}

.post-header {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px;
}

.post-header img {
  width: 40px;
  height: 40px;
  border-radius: 50%;
}

.post-image {
  width: 100%;
  max-height: 400px;
  object-fit: cover;
}

.post-actions {
  padding: 10px 12px;
  font-size: 22px;
}

.post-actions span {
  margin-right: 10px;
  cursor: pointer;
}

.caption {
  padding: 0 12px;
  font-size: 14px;
}

/* RIGHT PANEL */
.right-panel {
  background: #ffffff;
  padding: 15px;
  border-radius: 10px;
  height: fit-content;
}

.right-panel h3 {
  margin-bottom: 10px;
}

.right-panel p {
  padding: 8px 0;
  cursor: pointer;
  color: #1877f2;
}

/* RESPONSIVE */
@media (max-width: 900px) {
  .container {
    grid-template-columns: 1fr;
  }

  .sidebar,
  .right-panel {
    display: none;
  }

  .search-box {
    display: none;
  }
}