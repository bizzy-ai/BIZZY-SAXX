<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Medical Study Group</title>

  <style>

    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family:Arial, sans-serif;
    }

    body{
      background:#f4f8fb;
      color:#222;
    }

    header{
      background:#0b3d91;
      color:white;
      padding:20px;
      display:flex;
      justify-content:space-between;
      align-items:center;
    }

    header h1{
      font-size:28px;
    }

    nav a{
      color:white;
      text-decoration:none;
      margin-left:20px;
      font-weight:bold;
    }

    .hero{
      text-align:center;
      padding:80px 20px;
      background:linear-gradient(to right,#0b3d91,#0e7490);
      color:white;
    }

    .hero h2{
      font-size:50px;
      margin-bottom:20px;
    }

    .hero p{
      font-size:20px;
      margin-bottom:30px;
    }

    .hero button{
      padding:15px 30px;
      border:none;
      background:#22c55e;
      color:white;
      border-radius:10px;
      font-size:18px;
      cursor:pointer;
    }

    .container{
      width:90%;
      margin:auto;
      padding:40px 0;
    }

    .cards{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:20px;
      margin-top:30px;
    }

    .card{
      background:white;
      padding:25px;
      border-radius:15px;
      box-shadow:0 4px 10px rgba(0,0,0,0.1);
    }

    .card h3{
      margin-bottom:15px;
      color:#0b3d91;
    }

    .progress-bar{
      background:#ddd;
      border-radius:20px;
      overflow:hidden;
      height:20px;
      margin-top:10px;
    }

    .progress{
      background:#22c55e;
      height:100%;
      width:70%;
    }

    .notes textarea{
      width:100%;
      height:150px;
      padding:15px;
      border-radius:10px;
      border:1px solid #ccc;
      margin-top:15px;
    }

    .notes button{
      margin-top:15px;
      padding:12px 25px;
      border:none;
      background:#0b3d91;
      color:white;
      border-radius:8px;
      cursor:pointer;
    }

    .quiz{
      margin-top:40px;
    }

    .quiz button{
      display:block;
      width:100%;
      margin-top:10px;
      padding:12px;
      border:none;
      background:#e5e7eb;
      border-radius:8px;
      cursor:pointer;
      text-align:left;
    }

    .quiz button:hover{
      background:#cbd5e1;
    }

    footer{
      background:#0b3d91;
      color:white;
      text-align:center;
      padding:20px;
      margin-top:50px;
    }

    .dark-mode{
      background:#111827;
      color:white;
    }

    .dark-mode .card{
      background:#1f2937;
      color:white;
    }

    .toggle-btn{
      background:#22c55e;
      border:none;
      padding:10px 20px;
      color:white;
      border-radius:8px;
      cursor:pointer;
    }

  </style>
</head>

<body>

  <header>

    <h1>MedStudy Group</h1>

    <nav>
      <a href="#">Home</a>
      <a href="#">Dashboard</a>
      <a href="#">Notes</a>
      <a href="#">Quiz</a>
      <a href="#">Resources</a>
    </nav>

    <button class="toggle-btn" onclick="toggleDarkMode()">
      Dark Mode
    </button>

  </header>

  <section class="hero">

    <h2>Grow Together As Medical Students</h2>

    <p>
      Study smarter, revise better, and collaborate effectively.
    </p>

    <button>
      Join Study Group
    </button>

  </section>

  <div class="container">

    <h2>Study Dashboard</h2>

    <div class="cards">

      <div class="card">
        <h3>Study Hours</h3>
        <p id="hours">24 Hours</p>
      </div>

      <div class="card">
        <h3>Study Streak</h3>
        <p>12 Days 🔥</p>
      </div>

      <div class="card">
        <h3>Reading Progress</h3>

        <div class="progress-bar">
          <div class="progress"></div>
        </div>

        <p>70% Completed</p>

      </div>

    </div>

    <section class="notes">

      <h2 style="margin-top:50px;">Lecture Notes</h2>

      <textarea id="noteInput" placeholder="Write your medical notes here..."></textarea>

      <button onclick="saveNote()">
        Save Notes
      </button>

      <div id="savedNotes"></div>

    </section>

    <section class="quiz">

      <h2>Quick Medical Quiz</h2>

      <div class="card">

        <h3>
          What is the functional unit of the kidney?
        </h3>

        <button onclick="checkAnswer(this,'wrong')">
          Neuron
        </button>

        <button onclick="checkAnswer(this,'correct')">
          Nephron
        </button>

        <button onclick="checkAnswer(this,'wrong')">
          Alveoli
        </button>

      </div>

    </section>

  </div>

  <footer>

    <p>
      Medical Study Group © 2026
    </p>

  </footer>

  <script>

    function toggleDarkMode(){
      document.body.classList.toggle("dark-mode");
    }

    function saveNote(){

      let note = document.getElementById("noteInput").value;

      if(note.trim() === ""){
        alert("Please write a note first.");
        return;
      }

      let noteDiv = document.createElement("div");

      noteDiv.classList.add("card");

      noteDiv.style.marginTop = "20px";

      noteDiv.innerHTML = `
        <h3>Saved Note</h3>
        <p>${note}</p>
      `;

      document.getElementById("savedNotes").appendChild(noteDiv);

      document.getElementById("noteInput").value = "";

    }

    function checkAnswer(button,status){

      if(status === "correct"){
        button.style.background = "#22c55e";
        alert("Correct Answer!");
      }
      else{
        button.style.background = "#ef4444";
        alert("Wrong Answer");
      }

    }

  </script>

</body>
</html>
