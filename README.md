# Daily-routine-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>StudyTrack | HSC 2027</title>

<style>
:root {
  --bg: #f4f6fb;
  --card: #ffffff;
  --text: #182230;
  --muted: #8490a5;
  --primary: #5969e8;
  --green: #20b486;
  --border: #e8eaf1;
}

body.dark {
  --bg: #101522;
  --card: #1c2535;
  --text: #f1f4fa;
  --muted: #9ba8bc;
  --border: #303b50;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: var(--bg);
  color: var(--text);
  transition: .2s;
}

header {
  background: var(--card);
  border-bottom: 1px solid var(--border);
  padding: 20px 6%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 23px;
  font-weight: 800;
  color: var(--primary);
}

.container {
  max-width: 1100px;
  margin: 35px auto;
  padding: 0 18px;
}

h1 {
  font-size: 28px;
}

.subtitle {
  color: var(--muted);
}

button {
  border: none;
  padding: 11px 15px;
  border-radius: 9px;
  cursor: pointer;
  font-weight: 600;
}

.primary {
  background: var(--primary);
  color: white;
}

.secondary {
  background: #e9ecff;
  color: #5362dc;
}

.delete {
  background: #ffeded;
  color: #d44b4b;
}

.stats {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 15px;
  margin: 25px 0;
}

.card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 20px;
}

.stats strong {
  display: block;
  font-size: 28px;
  margin-top: 10px;
}

.stats span {
  color: var(--muted);
  font-size: 12px;
}

.progress {
  height: 9px;
  background: var(--border);
  border-radius: 20px;
  overflow: hidden;
  margin-top: 12px;
}

.progress div {
  height: 100%;
  background: var(--primary);
  border-radius: 20px;
  transition: width .3s;
}

.green {
  background: var(--green) !important;
}

.toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
  margin: 30px 0 18px;
}

.subject {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 15px;
  padding: 20px;
  margin-bottom: 18px;
}

.subject-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.subject-header h2 {
  margin: 0;
  font-size: 19px;
}

.actions {
  display: flex;
  gap: 7px;
  flex-wrap: wrap;
}

.chapter {
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 15px;
  margin-top: 14px;
}

.chapter-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
}

.chapter-name {
  font-weight: bold;
}

.percent {
  color: var(--green);
  font-weight: bold;
}

.steps {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 9px;
  margin-top: 15px;
}

.step {
  display: flex;
  align-items: center;
  gap: 7px;
  padding: 12px 8px;
  border: 1px solid var(--border);
  border-radius: 9px;
  background: var(--card);
  font-size: 13px;
  cursor: pointer;
}

.step input {
  accent-color: var(--green);
  width: 16px;
  height: 16px;
}

.step:has(input:checked) {
  border-color: var(--green);
  background: #e8faf3;
  color: #147b5c;
}

.chapter-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 13px;
  gap: 10px;
}

.chapter-bottom small {
  color: var(--muted);
}

input[type="text"] {
  width: 100%;
  padding: 13px;
  margin: 10px 0;
  border: 1px solid var(--border);
  border-radius: 9px;
  background: var(--card);
  color: var(--text);
}

input[type="text"]:focus {
  outline: 2px solid var(--primary);
}

.modal {
  display: none;
  position: fixed;
  inset: 0;
  background: #0009;
  z-index: 10;
  align-items: center;
  justify-content: center;
  padding: 18px;
}

.modal-box {
  background: var(--card);
  padding: 25px;
  border-radius: 15px;
  width: 100%;
  max-width: 400px;
}

.empty {
  text-align: center;
  padding: 35px;
  color: var(--muted);
}

footer {
  text-align: center;
  padding: 30px;
  color: var(--muted);
  font-size: 12px;
}

@media(max-width:700px) {
  .stats {
    grid-template-columns: repeat(2,1fr);
  }

  .steps {
    grid-template-columns: repeat(2,1fr);
  }

  h1 {
    font-size: 23px;
  }

  header {
    padding: 17px 5%;
  }
}
</style>
</head>

<body>

<header>
  <div>
    <div class="logo">STUDYTRACK.</div>
    <small class="subtitle">HSC 2027 • Personal Workspace</small>
  </div>

  <button class="secondary" onclick="toggleDark()">
    🌙 Theme
  </button>
</header>

<div class="container">

  <h1>My Study Dashboard</h1>
  <p class="subtitle">
    Small progress every day creates big results.
  </p>

  <div class="stats">

    <div class="card">
      <span>TOTAL SUBJECTS</span>
      <strong id="totalSubjects">0</strong>
    </div>

    <div class="card">
      <span>TOTAL CHAPTERS</span>
      <strong id="totalChapters">0</strong>
    </div>

    <div class="card">
      <span>OVERALL PROGRESS</span>
      <strong id="overall">0%</strong>

      <div class="progress">
        <div id="overallBar"></div>
      </div>
    </div>

  </div>

  <div class="card">
    <div class="subject-header">
      <div>
        <h3>Overall Study Progress</h3>
        <small class="subtitle">
          Your complete syllabus performance
        </small>
      </div>
      <strong id="completedSteps">0/0</strong>
    </div>

    <div class="progress">
      <div class="green" id="mainBar"></div>
    </div>
  </div>

  <div class="toolbar">

    <div>
      <h2>My Subjects</h2>
      <small class="subtitle">Manage your HSC syllabus</small>
    </div>

    <button class="primary" onclick="openModal('subjectModal')">
      + Add Subject
    </button>

  </div>

  <input
    type="text"
    id="search"
    placeholder="Search subjects or chapters..."
    oninput="render()"
  >

  <div id="subjects"></div>

  <div class="toolbar">
    <h3>Data Management</h3>

    <div class="actions">
      <button class="secondary" onclick="exportData()">
        Export Data
      </button>

      <button class="secondary" onclick="document.getElementById('importFile').click()">
        Import Data
      </button>

      <input
        type="file"
        id="importFile"
        accept=".json"
        hidden
        onchange="importData(event)"
      >
    </div>
  </div>

</div>

<footer>
  STUDYTRACK • HSC 2027
</footer>

<!-- SUBJECT MODAL -->

<div class="modal" id="subjectModal">
  <div class="modal-box">

    <h3>Add New Subject</h3>

    <input
      type="text"
      id="subjectInput"
      placeholder="e.g. Physics 1st Paper"
    >

    <button class="primary" onclick="addSubject()">
      Save Subject
    </button>

    <button class="secondary" onclick="closeModal('subjectModal')">
      Cancel
    </button>

  </div>
</div>

<!-- CHAPTER MODAL -->

<div class="modal" id="chapterModal">
  <div class="modal-box">

    <h3>Add New Chapter</h3>

    <input
      type="text"
      id="chapterInput"
      placeholder="e.g. Vector"
    >

    <button class="primary" onclick="addChapter()">
      Save Chapter
    </button>

    <button class="secondary" onclick="closeModal('chapterModal')">
      Cancel
    </button>

  </div>
</div>

<script>

const steps = [
  "Book",
  "Note",
  "ACS",
  "QB",
  "Concept",
  "Class",
  "CQ Exam",
  "MCQ Exam"
];

const STORAGE_KEY = "hscStudyTrack";

let data = [];

let activeSubject = null;

// Load and upgrade previously saved data

try {
  const saved = JSON.parse(
    localStorage.getItem(STORAGE_KEY) ||
    localStorage.getItem("hscTracker") ||
    "[]"
  );

  if (Array.isArray(saved)) {
    data = saved;
  }

  data.forEach(subject => {
    subject.chapters.forEach(chapter => {
      chapter.completed = Array.from(
        {length: 8},
        (_, i) => Boolean(chapter.completed?.[i])
      );
    });
  });

} catch(e) {
  data = [];
}

function save() {
  localStorage.setItem(
    STORAGE_KEY,
    JSON.stringify(data)
  );

  render();
}

function openModal(id) {
  document.getElementById(id).style.display = "flex";
}

function closeModal(id) {
  document.getElementById(id).style.display = "none";
}

// Add subject

function addSubject() {

  const name = document
    .getElementById("subjectInput")
    .value.trim();

  if (!name) {
    alert("Enter subject name");
    return;
  }

  data.push({
    id: Date.now(),
    name,
    chapters: []
  });

  document.getElementById("subjectInput").value = "";

  closeModal("subjectModal");

  save();
}

// Add chapter

function prepareChapter(id) {

  activeSubject = id;

  openModal("chapterModal");
}

function addChapter() {

  const name = document
    .getElementById("chapterInput")
    .value.trim();

  if (!name) {
    alert("Enter chapter name");
    return;
  }

  const subject = data.find(
    s => s.id === activeSubject
  );

  if (!subject) return;

  subject.chapters.push({
    id: Date.now(),
    name,
    completed: Array(8).fill(false)
  });

  document.getElementById("chapterInput").value = "";

  closeModal("chapterModal");

  save();
}

// Toggle completion

function toggleStep(subjectId, chapterId, index) {

  const subject = data.find(
    s => s.id === subjectId
  );

  const chapter = subject.chapters.find(
    c => c.id === chapterId
  );

  chapter.completed[index] =
    !chapter.completed[index];

  save();
}

// Chapter percentage

function chapterProgress(chapter) {

  const done = chapter.completed.filter(Boolean).length;

  return Math.round(done / 8 * 100);
}

// Subject percentage

function subjectProgress(subject) {

  const total = subject.chapters.length * 8;

  if (!total) return 0;

  const done = subject.chapters.reduce(
    (sum, chapter) =>
      sum + chapter.completed.filter(Boolean).length,
    0
  );

  return Math.round(done / total * 100);
}

// Overall percentage

function overallProgress() {

  let total = 0;
  let done = 0;

  data.forEach(subject => {

    subject.chapters.forEach(chapter => {

      total += 8;

      done += chapter.completed.filter(Boolean).length;

    });

  });

  return total
    ? Math.round(done / total * 100)
    : 0;
}

// Delete subject

function deleteSubject(id) {

  if (!confirm("Delete this subject and all chapters?")) {
    return;
  }

  data = data.filter(s => s.id !== id);

  save();
}

// Delete chapter

function deleteChapter(subjectId, chapterId) {

  if (!confirm("Delete this chapter?")) {
    return;
  }

  const subject = data.find(
    s => s.id === subjectId
  );

  subject.chapters = subject.chapters.filter(
    c => c.id !== chapterId
  );

  save();
}

// Edit subject

function editSubject(id) {

  const subject = data.find(s => s.id === id);

  const name = prompt("Edit subject name:", subject.name);

  if (name && name.trim()) {
    subject.name = name.trim();
    save();
  }
}

// Edit chapter

function editChapter(subjectId, chapterId) {

  const subject = data.find(s => s.id === subjectId);

  const chapter = subject.chapters.find(
    c => c.id === chapterId
  );

  const name = prompt("Edit chapter name:", chapter.name);

  if (name && name.trim()) {
    chapter.name = name.trim();
    save();
  }
}

// Dark mode

function toggleDark() {

  document.body.classList.toggle("dark");

  localStorage.setItem(
    "studyTheme",
    document.body.classList.contains("dark")
      ? "dark"
      : "light"
  );
}

// HTML escaping

function escapeHTML(value) {

  return String(value).replace(/[&<>"']/g, char => ({
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&#39;"
  })[char]);

}

// Render dashboard

function render() {

  const totalSubjects = data.length;

  let totalChapters = 0;
  let totalSteps = 0;
  let completed = 0;

  data.forEach(subject => {

    totalChapters += subject.chapters.length;

    subject.chapters.forEach(chapter => {

      totalSteps += 8;

      completed += chapter.completed.filter(Boolean).length;

    });

  });

  const overall = overallProgress();

  document.getElementById("totalSubjects").textContent =
    totalSubjects;

  document.getElementById("totalChapters").textContent =
    totalChapters;

  document.getElementById("overall").textContent =
    overall + "%";

  document.getElementById("overallBar").style.width =
    overall + "%";

  document.getElementById("mainBar").style.width =
    overall + "%";

  document.getElementById("completedSteps").textContent =
    completed + "/" + totalSteps;

  const container = document.getElementById("subjects");

  const search = document
    .getElementById("search")
    .value.toLowerCase();

  const filtered = data.map(subject => ({
    ...subject,
    chapters: subject.chapters.filter(chapter =>
      subject.name.toLowerCase().includes(search) ||
      chapter.name.toLowerCase().includes(search)
    )
  })).filter(subject =>
    subject.name.toLowerCase().includes(search) ||
    subject.chapters.length > 0
  );

  if (filtered.length === 0) {

    container.innerHTML = `
      <div class="card empty">
        <h3>No subjects found</h3>
        <p>Add a subject or try another search.</p>
      </div>
    `;

    return;
  }

  container.innerHTML = filtered.map(subject => {

    const progress = subjectProgress(subject);

    return `

      <div class="subject">

        <div class="subject-header">

          <div>

            <h2>${escapeHTML(subject.name)}</h2>

            <small class="subtitle">
              ${subject.chapters.length} Chapters
            </small>

          </div>

          <div class="actions">

            <button class="secondary"
              onclick="prepareChapter(${subject.id})">
              + Chapter
            </button>

            <button class="secondary"
              onclick="editSubject(${subject.id})">
              Edit
            </button>

            <button class="delete"
              onclick="deleteSubject(${subject.id})">
              Delete
            </button>

          </div>

        </div>

        <div style="margin-top:18px">

          <div class="subject-header">

            <small>Subject Completion</small>

            <strong>${progress}%</strong>

          </div>

          <div class="progress">
            <div class="green"
              style="width:${progress}%">
            </div>
          </div>

        </div>

        ${subject.chapters.length === 0
          ? `<p class="empty">No chapters added yet.</p>`
          : subject.chapters.map(chapter => {

            const cp = chapterProgress(chapter);

            const done = chapter.completed.filter(Boolean).length;

            return `

              <div class="chapter">

                <div class="chapter-top">

                  <span class="chapter-name">
                    ${escapeHTML(chapter.name)}
                  </span>

                  <span class="percent">
                    ${cp}%
                  </span>

                </div>

                <div class="progress">
                  <div style="width:${cp}%"></div>
                </div>

                <div class="steps">

                  ${steps.map((step,index) => `

                    <label class="step">

                      <input
                        type="checkbox"
                        ${chapter.completed[index] ? "checked" : ""}
                        onchange="toggleStep(
                          ${subject.id},
                          ${chapter.id},
                          ${index}
                        )"
                      >

                      ${step}

                    </label>

                  `).join("")}

                </div>

                <div class="chapter-bottom">

                  <small>
                    ${done}/8 completed
                  </small>

                  <div class="actions">

                    <button class="secondary"
                      onclick="editChapter(
                        ${subject.id},
                        ${chapter.id}
                      )">
                      Edit
                    </button>

                    <button class="delete"
                      onclick="deleteChapter(
                        ${subject.id},
                        ${chapter.id}
                      )">
                      Remove
                    </button>

                  </div>

                </div>

              </div>

            `;

          }).join("")
        }

      </div>

    `;

  }).join("");

}

// Export data

function exportData() {

  const blob = new Blob(
    [JSON.stringify(data, null, 2)],
    {type: "application/json"}
  );

  const url = URL.createObjectURL(blob);

  const a = document.createElement("a");

  a.href = url;
  a.download = "HSC-StudyTrack-Backup.json";

  a.click();

  URL.revokeObjectURL(url);
}

// Import data

function importData(event) {

  const file = event.target.files[0];

  if (!file) return;

  const reader = new FileReader();

  reader.onload = () => {

    try {

      const imported = JSON.parse(reader.result);

      if (!Array.isArray(imported) ||
          !imported.every(s =>
            s && typeof s.name === "string" &&
            Array.isArray(s.chapters) &&
            s.chapters.every(c =>
              c && typeof c.name === "string"
            )
          )) {
        throw new Error("Invalid backup");
      }

      data = imported.map(subject => ({
        id: Number.isSafeInteger(subject.id)
          ? subject.id : Date.now() + Math.random(),

        name: subject.name,

        chapters: subject.chapters.map(chapter => ({
          id: Number.isSafeInteger(chapter.id)
            ? chapter.id : Date.now() + Math.random(),

          name: chapter.name,

          completed: Array.from(
            {length: 8},
            (_,i) => Boolean(chapter.completed?.[i])
          )
        }))
      }));

      save();

      alert("Data imported successfully!");

    } catch(e) {

      alert("Invalid backup file.");

    }

    event.target.value = "";

  };

  reader.readAsText(file);
}

// Restore theme

if (localStorage.getItem("studyTheme") === "dark") {
  document.body.classList.add("dark");
}

// Initial render

render();

</script>

</body>
</html>
