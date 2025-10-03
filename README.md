body {
  margin: 0;
  font-family: Arial, sans-serif;
  line-height: 1.6;
  background: #fdf6f9;
  color: #333;
}
header {
  background: #d63384;
  color: #fff;
  padding: 10px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
header h1 { margin: 0; font-size: 20px; }
nav { display: flex; }
nav a {
  color: #fff;
  text-decoration: none;
  margin-left: 15px;
  font-size: 14px;
}
.menu-toggle { display: none; cursor: pointer; }
.container {
  max-width: 900px;
  margin: auto;
  padding: 20px;
}
.section {
  background: #fff;
  margin-bottom: 20px;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}
h2 { color: #d63384; }
footer {
  text-align: center;
  padding: 15px;
  background: #d63384;
  color: #fff;
  margin-top: 30px;
}
@media (max-width: 600px) {
  nav { display: none; flex-direction: column; }
  nav a { margin: 10px 0; }
  .menu-toggle { display: block; color: #fff; font-size: 20px; }
}
