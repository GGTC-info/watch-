# watch-

<section class="ggtc-qk-ecosystem">
  <h1>Welcome to GGTC Quantum Kids 🚀</h1>
  <p class="qk-subtitle">Where Learning Meets Fun, Discovery, Creativity, and Future Skills</p>

  <div class="qk-tabs">
    <button onclick="qkOpenMission('space')">🌌 Space Mission</button>
    <button onclick="qkOpenMission('science')">🔬 Science Lab</button>
    <button onclick="qkOpenMission('tech')">💻 Tech Builder</button>
    <button onclick="qkOpenMission('art')">🎨 Creative Studio</button>
  </div>

  <div id="qkMissionBox" class="qk-box">
    <h2>Choose Your Mission</h2>
    <p>Select a learning path above. Complete lessons, answer questions, unlock badges, and ask the Quantum Kids AI Tutor for help.</p>
  </div>

  <div class="qk-actions">
    <button onclick="qkReadAloud()">🔊 Read Aloud</button>
    <button onclick="qkStartQuiz()">🧠 Start Quiz</button>
    <button onclick="qkResetProgress()">♻ Reset Progress</button>
  </div>

  <div id="qkQuizBox" class="qk-box qk-hidden"></div>

  <div class="qk-tutor">
    <h2>🤖 Quantum Kids AI Tutor</h2>
    <p>Ask a learning question.</p>
    <input id="qkTutorInput" placeholder="Example: What is energy?" />
    <button onclick="qkAskTutor()">Ask Tutor</button>
    <div id="qkTutorAnswer" class="qk-answer">Tutor answer will appear here.</div>
  </div>

  <div class="qk-dashboard">
    <h2>Parent / Teacher Dashboard</h2>
    <p>Missions Completed: <strong><span id="qkProgressCount">0</span>/4</strong></p>
    <p>Badges Earned:</p>
    <div id="qkBadges" class="qk-badges">No badges yet.</div>
  </div>
</section>

<style>
.ggtc-qk-ecosystem {
  padding: 80px 20px;
  color: #fff;
  text-align: center;
  font-family: Arial, sans-serif;
  background:
    radial-gradient(circle at top left, rgba(0,255,213,.28), transparent 36%),
    radial-gradient(circle at bottom right, rgba(120,120,255,.28), transparent 40%),
    linear-gradient(135deg, #001425, #003d5c, #001425);
}

.ggtc-qk-ecosystem h1 {
  font-size: clamp(38px, 6vw, 72px);
  margin: 0;
  text-shadow: 0 0 24px rgba(0,255,213,.75);
}

.qk-subtitle {
  color: #bffff3;
  font-size: 20px;
}

.qk-tabs,
.qk-actions {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 12px;
  margin: 28px 0;
}

.qk-tabs button,
.qk-actions button,
.qk-tutor button {
  cursor: pointer;
  padding: 13px 18px;
  border: none;
  border-radius: 999px;
  background: #00ffd5;
  color: #002b36;
  font-weight: 700;
  transition: .25s ease;
}

.qk-tabs button:hover,
.qk-actions button:hover,
.qk-tutor button:hover {
  transform: scale(1.06);
  background: #7affff;
}

.qk-box,
.qk-tutor,
.qk-dashboard {
  max-width: 900px;
  margin: 24px auto;
  padding: 24px;
  border-radius: 22px;
  background: rgba(0,0,0,.35);
  border: 1px solid rgba(0,255,213,.4);
  text-align: left;
}

.qk-box h2,
.qk-tutor h2,
.qk-dashboard h2 {
  color: #7affff;
  margin-top: 0;
}

.qk-box p,
.qk-tutor p,
.qk-dashboard p {
  color: #eaffff;
  line-height: 1.6;
}

.qk-hidden {
  display: none;
}

.qk-tutor input {
  width: 100%;
  padding: 14px;
  border-radius: 14px;
  border: 1px solid rgba(0,255,213,.4);
  background: #001425;
  color: #fff;
  margin: 12px 0;
}

.qk-answer {
  margin-top: 16px;
  padding: 16px;
  border-radius: 16px;
  background: rgba(0,255,213,.1);
  color: #eaffff;
  line-height: 1.6;
}

.qk-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.qk-badge {
  display: inline-block;
  padding: 9px 14px;
  border-radius: 999px;
  background: linear-gradient(90deg, #00ffd5, #ffe66d);
  color: #002b36;
  font-weight: 700;
}
</style>

<script>
let qkCurrentMission = "";
let qkCurrentText = "";

const qkCompleted = new Set(JSON.parse(localStorage.getItem("qkCompleted") || "[]"));

const qkMissions = {
  space: {
    title: "🌌 Space Mission",
    text: "Space is full of stars, planets, moons, and mysteries. In this mission, learners explore how curiosity helps us understand the universe.",
    quiz: "What do we find in space?",
    options: ["Stars and planets", "Only shoes", "Nothing"],
    answer: 0,
    badge: "Space Explorer Badge"
  },
  science: {
    title: "🔬 Science Lab",
    text: "Science helps us ask questions, test ideas, and discover how the world works. Every experiment starts with curiosity.",
    quiz: "What does science help us do?",
    options: ["Ask and test ideas", "Stop learning", "Hide questions"],
    answer: 0,
    badge: "Science Thinker Badge"
  },
  tech: {
    title: "💻 Tech Builder",
    text: "Technology is created by people solving problems. Coding, design, robotics, and AI are tools that help us build the future.",
    quiz: "What can technology help us do?",
    options: ["Build solutions", "Never create", "Forget ideas"],
    answer: 0,
    badge: "Tech Builder Badge"
  },
  art: {
    title: "🎨 Creative Studio",
    text: "Art helps us express ideas, emotions, stories, and imagination. Creativity is part of science, technology, and learning too.",
    quiz: "What does art help us express?",
    options: ["Ideas and imagination", "Nothing", "Only numbers"],
    answer: 0,
    badge: "Creative Genius Badge"
  }
};

function qkOpenMission(id) {
  qkCurrentMission = id;
  const mission = qkMissions[id];
  qkCurrentText = mission.text;

  document.getElementById("qkMissionBox").innerHTML = `
    <h2>${mission.title}</h2>
    <p>${mission.text}</p>
    <p><strong>Mission Goal:</strong> Read, listen, complete the quiz, and unlock your badge.</p>
  `;

  document.getElementById("qkQuizBox").classList.add("qk-hidden");
}

function qkReadAloud() {
  if (!qkCurrentText || !("speechSynthesis" in window)) return;

  const voice = new SpeechSynthesisUtterance(qkCurrentText);
  voice.rate = 0.88;
  voice.pitch = 1.12;
  speechSynthesis.cancel();
  speechSynthesis.speak(voice);
}

function qkStartQuiz() {
  if (!qkCurrentMission) return;

  const mission = qkMissions[qkCurrentMission];
  const box = document.getElementById("qkQuizBox");

  box.classList.remove("qk-hidden");
  box.innerHTML = `
    <h2>🧠 Quiz Challenge</h2>
    <p>${mission.quiz}</p>
    ${mission.options.map((option, index) =>
      `<button onclick="qkCheckAnswer(${index})">${option}</button>`
    ).join("<br><br>")}
  `;
}

function qkCheckAnswer(index) {
  const mission = qkMissions[qkCurrentMission];
  const box = document.getElementById("qkQuizBox");

  if (index === mission.answer) {
    qkCompleted.add(qkCurrentMission);
    localStorage.setItem("qkCompleted", JSON.stringify([...qkCompleted]));
    qkUpdateDashboard();

    box.innerHTML = `
      <h2>🎉 Correct!</h2>
      <p>You completed the mission and earned the ${mission.badge}.</p>
      <span class="qk-badge">${mission.badge}</span>
    `;
  } else {
    box.innerHTML = `<h2>Try Again 🌟</h2><p>Good effort. Go back to the mission and try once more.</p>`;
  }
}

function qkAskTutor() {
  const input = document.getElementById("qkTutorInput").value.trim().toLowerCase();
  const answer = document.getElementById("qkTutorAnswer");

  if (!input) {
    answer.textContent = "Ask me something about space, science, technology, art, or learning.";
    return;
  }

  if (input.includes("space")) {
    answer.textContent = "Space is the huge area beyond Earth where stars, planets, moons, and galaxies exist.";
  } else if (input.includes("energy")) {
    answer.textContent = "Energy is what makes things move, light up, heat up, or change.";
  } else if (input.includes("ai") || input.includes("artificial intelligence")) {
    answer.textContent = "AI is technology that helps computers learn patterns and assist people with tasks.";
  } else if (input.includes("science")) {
    answer.textContent = "Science is a way to ask questions, test ideas, and learn how things work.";
  } else if (input.includes("art")) {
    answer.textContent = "Art is a way to share ideas, feelings, imagination, and stories.";
  } else {
    answer.textContent = "Great question! Try connecting it to science, space, technology, art, or creativity.";
  }
}

function qkUpdateDashboard() {
  document.getElementById("qkProgressCount").textContent = qkCompleted.size;

  const badgeBox = document.getElementById("qkBadges");

  if (qkCompleted.size === 0) {
    badgeBox.textContent = "No badges yet.";
    return;
  }

  badgeBox.innerHTML = [...qkCompleted].map(id =>
    `<span class="qk-badge">${qkMissions[id].badge}</span>`
  ).join("");
}

function qkResetProgress() {
  qkCompleted.clear();
  localStorage.removeItem("qkCompleted");
  qkUpdateDashboard();
}

qkUpdateDashboard();
</script>