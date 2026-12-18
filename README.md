
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PDF ChatBot AI</title>

<!-- PDF.js -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>

<style>
* {
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body {
    background:#090d1e;
    color:white;
    min-height:100vh;
}

button {
    cursor:pointer;
    border:none;
}

.hidden {display:none!important;}

.login-page {
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    padding:20px;
    background:radial-gradient(circle at top,#38246b,#090d1e 65%);
}

.login-box {
    width:100%;
    max-width:420px;
    padding:35px;
    border:1px solid #6552a5;
    border-radius:22px;
    background:#171a35;
    box-shadow:0 15px 60px #0008;
}

.logo {
    text-align:center;
    font-size:32px;
    font-weight:bold;
    color:#b9a1ff;
    margin-bottom:10px;
}

.subtitle {
    text-align:center;
    color:#aab2d2;
    margin-bottom:25px;
}

input {
    width:100%;
    padding:13px;
    margin:9px 0;
    border:1px solid #48466f;
    border-radius:10px;
    background:#222744;
    color:white;
    outline:none;
}

.primary {
    width:100%;
    padding:13px;
    border-radius:10px;
    color:white;
    font-weight:bold;
    background:linear-gradient(90deg,#8455ff,#00c9d8);
    margin-top:12px;
}

.switch {
    text-align:center;
    margin-top:18px;
    color:#bba8ff;
    cursor:pointer;
}

.app {
    display:flex;
    min-height:100vh;
}

.sidebar {
    width:250px;
    background:#11162a;
    border-right:1px solid #33375d;
    padding:22px;
    display:flex;
    flex-direction:column;
    gap:18px;
}

.brand {
    font-size:23px;
    color:#a990ff;
    font-weight:bold;
}

.side-btn {
    padding:13px;
    color:#d4d8f5;
    background:#202541;
    border-radius:10px;
    text-align:left;
    margin-top:5px;
}

.side-btn:hover {
    background:#493b83;
}

.main {
    flex:1;
    padding:25px;
    min-width:0;
}

.topbar {
    display:flex;
    justify-content:space-between;
    align-items:center;
    gap:10px;
    flex-wrap:wrap;
    margin-bottom:25px;
}

.welcome {
    font-size:25px;
}

.user {
    background:#222747;
    padding:12px 17px;
    border-radius:20px;
    color:#b9a6ff;
}

.hero {
    background:linear-gradient(120deg,#352365,#173d5e);
    border:1px solid #6754a8;
    padding:25px;
    border-radius:20px;
    margin-bottom:22px;
}

.hero h2 {
    font-size:28px;
    margin-bottom:10px;
}

.hero p {color:#d0d7f5;}

.cards {
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:15px;
    margin-bottom:22px;
}

.card {
    background:#171e38;
    border:1px solid #373e67;
    padding:20px;
    border-radius:16px;
}

.card h3 {
    color:#9d8aff;
    margin-bottom:10px;
}

.card p {
    font-size:25px;
    font-weight:bold;
}

.panel {
    background:#171e38;
    border:1px solid #41436b;
    border-radius:17px;
    padding:20px;
    margin-bottom:20px;
}

.panel h2 {
    margin-bottom:16px;
}

.upload {
    border:2px dashed #8066dc;
    border-radius:15px;
    padding:25px;
    text-align:center;
    background:#202542;
}

.chat-box {
    height:320px;
    overflow-y:auto;
    padding:10px;
    background:#10162b;
    border-radius:12px;
    margin-bottom:12px;
}

.message {
    padding:12px;
    border-radius:12px;
    margin:10px 0;
    max-width:85%;
    line-height:1.5;
    overflow-wrap:anywhere;
}

.bot {
    background:#30275a;
    margin-right:auto;
}

.me {
    background:#14526a;
    margin-left:auto;
}

.chat-controls {
    display:flex;
    gap:10px;
}

.chat-controls input {
    flex:1;
    margin:0;
}

.chat-controls button {
    padding:12px 20px;
    background:#7655e9;
    color:white;
    border-radius:10px;
}

#pdfText {
    max-height:250px;
    overflow:auto;
    white-space:pre-wrap;
    font-size:13px;
    color:#c8d0e8;
}

@media(max-width:750px) {
    .app {flex-direction:column;}
    .sidebar {
        width:100%;
        flex-direction:row;
        flex-wrap:wrap;
        align-items:center;
    }
    .cards {grid-template-columns:1fr;}
    .main {padding:15px;}
}
</style>
</head>

<body>

<!-- LOGIN -->

<section class="login-page" id="loginPage">
<div class="login-box">

<div class="logo">📚 DocuMind AI</div>
<p class="subtitle">Your Intelligent PDF Assistant</p>

<div id="loginForm">
<h2>Welcome Back!</h2>
<input id="loginEmail" placeholder="Email Address">
<input id="loginPassword" type="password" placeholder="Password">
<button class="primary" onclick="login()">LOGIN</button>
<p class="switch" onclick="showRegister()">Create New Account</p>
</div>

<div id="registerForm" class="hidden">
<h2>Create Account</h2>
<input id="regName" placeholder="Full Name">
<input id="regEmail" placeholder="Email Address">
<input id="regPassword" type="password" placeholder="Password">
<button class="primary" onclick="register()">REGISTER</button>
<p class="switch" onclick="showLogin()">Already have an account? Login</p>
</div>

</div>
</section>

<!-- DASHBOARD -->

<section class="app hidden" id="dashboard">

<aside class="sidebar">
<div class="brand">📚 DocuMind</div>
<button class="side-btn" onclick="newChat()">➕ New Chat</button>
<button class="side-btn" onclick="document.getElementById('pdfUpload').click()">📂 Upload PDF</button>
<button class="side-btn" onclick="summary()">✨ PDF Summary</button>
<button class="side-btn" onclick="downloadHistory()">📥 Export JSON</button>
<button class="side-btn" onclick="logout()">🚪 Logout</button>
</aside>

<main class="main">

<div class="topbar">
<h2 class="welcome">Welcome, <span id="username"></span> 👋</h2>
<div class="user">🟢 Online</div>
</div>

<div class="hero">
<h2>🤖 Your AI Document Assistant</h2>
<p>Upload your PDF, ask questions and discover knowledge instantly.</p>
</div>

<div class="cards">
<div class="card">
<h3>📚 Documents</h3>
<p id="docCount">0</p>
</div>
<div class="card">
<h3>💬 Messages</h3>
<p id="msgCount">0</p>
</div>
<div class="card">
<h3>🧠 AI Assistant</h3>
<p>Ready</p>
</div>
</div>

<div class="panel">
<h2>📂 Upload PDF</h2>

<div class="upload">
<p>📄 Drag your PDF or choose a file</p>
<input type="file" id="pdfUpload" accept=".pdf" multiple>
<button class="primary" onclick="processPDF()">Process Documents</button>
</div>

<div id="pdfInfo"></div>
</div>

<div class="panel">
<h2>💬 Chat With Your PDF</h2>

<div class="chat-box" id="chatBox">
<div class="message bot">
Hello! 👋 Welcome to DocuMind AI.
Upload a PDF and ask questions about it.
</div>
</div>

<div class="chat-controls">
<input id="question" placeholder="Ask anything about your PDF..."
onkeydown="if(event.key==='Enter')sendMessage()">
<button onclick="sendMessage()">Send ➤</button>
</div>
</div>

<div class="panel">
<h2>📖 PDF Extracted Content</h2>
<div id="pdfText">Your PDF text will appear here.</div>
</div>

</main>
</section>

<script>

// JSON DATA
let users = JSON.parse(localStorage.getItem("docuUsers") || "[]");
let history = [];
let pdfChunks = [];
let currentUser = null;

pdfjsLib.GlobalWorkerOptions.workerSrc =
"https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";

// LOGIN / REGISTER

function showRegister(){
    document.getElementById("loginForm").classList.add("hidden");
    document.getElementById("registerForm").classList.remove("hidden");
}

function showLogin(){
    document.getElementById("registerForm").classList.add("hidden");
    document.getElementById("loginForm").classList.remove("hidden");
}

function register(){
    let name = document.getElementById("regName").value.trim();
    let email = document.getElementById("regEmail").value.trim().toLowerCase();
    let password = document.getElementById("regPassword").value;

    if(!name || !email || password.length < 8){
        alert("Enter valid details. Password must have at least 8 characters.");
        return;
    }

    if(users.some(u=>u.email===email)){
        alert("Account already exists!");
        return;
    }

    users.push({name,email,password});
    localStorage.setItem("docuUsers",JSON.stringify(users));

    alert("Registration successful!");
    showLogin();
}

function login(){
    let email = document.getElementById("loginEmail").value.trim().toLowerCase();
    let password = document.getElementById("loginPassword").value;

    let user = users.find(
        u=>u.email===email && u.password===password
    );

    if(!user){
        alert("Invalid login details!");
        return;
    }

    currentUser = user;
    document.getElementById("username").textContent=user.name;
    document.getElementById("loginPage").classList.add("hidden");
    document.getElementById("dashboard").classList.remove("hidden");
}

function logout(){
    currentUser=null;
    pdfChunks=[];
    history=[];
    document.getElementById("dashboard").classList.add("hidden");
    document.getElementById("loginPage").classList.remove("hidden");
    document.getElementById("pdfText").textContent="Your PDF text will appear here.";
    document.getElementById("chatBox").innerHTML="";
    document.getElementById("docCount").textContent="0";
    document.getElementById("msgCount").textContent="0";
}

// PDF PROCESSING

async function processPDF(){

    const files = document.getElementById("pdfUpload").files;

    if(!files.length){
        alert("Please select a PDF!");
        return;
    }

    pdfChunks=[];
    let fullText="";

    for(const file of files){

        if(file.size > 15*1024*1024){
            alert(file.name+" is too large. Maximum 15 MB.");
            continue;
        }

        try{
            let buffer=await file.arrayBuffer();
            let pdf=await pdfjsLib.getDocument({data:buffer}).promise;

            for(let i=1;i<=pdf.numPages;i++){

                let page=await pdf.getPage(i);
                let content=await page.getTextContent();

                let text=content.items.map(x=>x.str).join(" ");

                let chunk={
                    file:file.name,
                    page:i,
                    text:text
                };

                pdfChunks.push(chunk);
                fullText+=`\n[${file.name} | Page ${i}]\n${text}\n`;
            }
        }catch(error){
            alert("Unable to read "+file.name);
        }
    }

    document.getElementById("pdfText").textContent=
        fullText.slice(0,15000);

    document.getElementById("docCount").textContent=files.length;

    document.getElementById("pdfInfo").innerHTML=
        "<p style='color:#62e8b0;margin-top:12px'>✅ PDF processing completed!</p>";

    addMessage("bot","Your PDF is ready! Ask me questions about the document.");
}

// CHAT

function addMessage(role,text){

    const box=document.getElementById("chatBox");
    const div=document.createElement("div");

    div.className="message "+(role==="user"?"me":"bot");
    div.textContent=text;

    box.appendChild(div);
    box.scrollTop=box.scrollHeight;

    if(role==="user" || role==="bot"){
        history.push({role,content:text,time:new Date().toISOString()});
    }

    document.getElementById("msgCount").textContent=history.length;
}

function retrieve(question){

    let words=question.toLowerCase().match(/[a-z0-9]{3,}/g)||[];

    return pdfChunks.map(chunk=>{
        let content=chunk.text.toLowerCase();
        let score=words.filter(w=>content.includes(w)).length;
        return {...chunk,score};
    })
    .filter(c=>c.score>0)
    .sort((a,b)=>b.score-a.score)
    .slice(0,5);
}

function sendMessage(){

    let input=document.getElementById("question");
    let question=input.value.trim();

    if(!question)return;

    if(!pdfChunks.length){
        alert("Please upload and process a PDF first!");
        return;
    }

    addMessage("user",question);
    input.value="";

    let results=retrieve(question);

    if(!results.length){
        addMessage("bot","I couldn't find matching information in the uploaded PDF. Try using different keywords.");
        return;
    }

    let answer="📚 Relevant information from your PDF:\n\n";

    results.forEach(item=>{
        answer+=`📄 ${item.file} | Page ${item.page}\n`;
        answer+=item.text.slice(0,700)+"\n\n";
    });

    answer+="Note: This is keyword-based document retrieval, not an LLM-generated answer. Connect a secure backend to enable Gemini AI responses.";

    addMessage("bot",answer);
}

// SUMMARY

function summary(){

    if(!pdfChunks.length){
        alert("Upload a PDF first!");
        return;
    }

    let text=pdfChunks.slice(0,10)
        .map(c=>c.text).join(" ");

    let summaryText=text.slice(0,1800);

    addMessage("bot","✨ EXTRACTED DOCUMENT OVERVIEW\n\n"+summaryText+
    "\n\nThis is an extracted-text preview, not an AI-generated summary.");
}

// CHAT MANAGEMENT

function newChat(){
    history=[];
    document.getElementById("chatBox").innerHTML=
    '<div class="message bot">New conversation started! Upload or ask about your PDF.</div>';
    document.getElementById("msgCount").textContent="0";
}

function downloadHistory(){

    let data=JSON.stringify({
        user:currentUser?.email,
        history:history
    },null,2);

    let blob=new Blob([data],{type:"application/json"});
    let url=URL.createObjectURL(blob);
    let a=document.createElement("a");

    a.href=url;
    a.download="documind_chat_history.json";
    a.click();

    URL.revokeObjectURL(url);
}

</script>
</body>
</html>
