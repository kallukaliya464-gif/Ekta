<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ektabinimayastha</title>
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
<style>
  * { box-sizing: border-box; margin:0; padding:0; }
  body { font-family: 'Roboto', sans-serif; background:#f0f4f8; color:#333; line-height:1.6; }
  header { background:#2c3e50; color:white; padding:30px 0; text-align:center; }
  header h1 { font-size:2.5em; margin-bottom:5px; }
  nav { margin-top:10px; }
  nav a { color:white; text-decoration:none; margin:0 15px; font-weight:500; }
  nav a:hover { text-decoration:underline; }
  .container { width:90%; max-width:1200px; margin:30px auto; background:white; padding:25px; border-radius:12px; box-shadow:0 4px 8px rgba(0,0,0,0.05); }
  h2 { color:#2c3e50; margin-bottom:15px; }
  table { width:100%; border-collapse:collapse; margin-bottom:20px; }
  th, td { border:1px solid #ccc; padding:10px; text-align:center; }
  th { background:#3498db; color:white; }
  tr:nth-child(even) { background:#f2f2f2; }
  input, textarea { padding:8px; margin-bottom:10px; border:1px solid #ccc; border-radius:6px; width:100%; }
  button { padding:10px 15px; background:#3498db; color:white; border:none; border-radius:6px; cursor:pointer; }
  button:hover { background:#2980b9; }
  .action-btn { margin:0 5px; }
  .flex { display:flex; flex-wrap:wrap; gap:20px; }
  .half { flex:1; min-width:300px; }
  .section-header { margin-bottom:15px; font-weight:700; font-size:1.2em; color:#2c3e50; }
  .chart { text-align:center; padding:15px; border-radius:10px; background:#ecf0f1; margin-bottom:20px; }
  footer { text-align:center; padding:15px; background:#2c3e50; color:white; margin-top:30px; }
</style>
</head>
<body>

<header>
  <h1>Ektabinimayastha</h1>
  <nav>
    <a href="#objectives">Objectives</a>
    <a href="#clientsSection">Clients</a>
    <a href="#applicationSection">Applications</a>
    <a href="#dashboard">Dashboard</a>
  </nav>
</header>

<div class="container" id="objectives">
  <h2>Our Objectives</h2>
  <ul>
    <li>Provide financial support and loans to members.</li>
    <li>Promote collective savings and investment.</li>
    <li>Enhance financial literacy in the community.</li>
    <li>Encourage sustainable and transparent operations.</li>
    <li>Support social welfare initiatives and local development.</li>
  </ul>
</div>

<div class="container" id="dashboard">
  <h2>Dashboard</h2>
  <div class="flex">
    <div class="chart half" id="totalClients">Total Clients: 0</div>
    <div class="chart half" id="totalDebt">Total Debt: NPR 0</div>
    <div class="chart half" id="totalSavings">Total Savings: NPR 0</div>
    <div class="chart half" id="pendingApps">Pending Applications: 0</div>
  </div>
</div>

<div class="container" id="clientsSection">
  <h2>Clients Management</h2>
  <form id="clientForm">
    <input type="hidden" id="clientIndex">
    <input type="text" id="name" placeholder="Client Name" required>
    <input type="text" id="contact" placeholder="Contact Number" required>
    <input type="date" id="joinDate" placeholder="Membership Date" required>
    <input type="number" id="debt" placeholder="Debt (NPR)" required>
    <input type="number" id="savings" placeholder="Savings (NPR)" required>
    <button type="submit">Add / Update Client</button>
  </form>
  <table id="clientsTable">
    <thead>
      <tr>
        <th>Name</th>
        <th>Contact</th>
        <th>Membership Date</th>
        <th>Debt (NPR)</th>
        <th>Savings (NPR)</th>
        <th>Actions</th>
      </tr>
    </thead>
    <tbody></tbody>
  </table>
</div>

<div class="container" id="applicationSection">
  <h2>Member Applications</h2>
  <form id="applicationForm">
    <input type="text" id="appName" placeholder="Full Name" required>
    <input type="text" id="appContact" placeholder="Contact Number" required>
    <input type="email" id="appEmail" placeholder="Email" required>
    <textarea id="appReason" placeholder="Why do you want to join?" rows="3" required></textarea>
    <button type="submit">Submit Application</button>
  </form>
  <table id="applicationsTable">
    <thead>
      <tr>
        <th>Name</th>
        <th>Contact</th>
        <th>Email</th>
        <th>Reason</th>
        <th>Actions</th>
      </tr>
    </thead>
    <tbody></tbody>
  </table>
</div>

<script>
  // ---- CLIENT MANAGEMENT ----
  let clients = JSON.parse(localStorage.getItem('clients')) || [];
  const clientForm = document.getElementById('clientForm');
  const clientsTable = document.getElementById('clientsTable').getElementsByTagName('tbody')[0];

  function renderClients() {
    clientsTable.innerHTML = '';
    clients.forEach((client, index) => {
      const row = clientsTable.insertRow();
      row.insertCell(0).innerText = client.name;
      row.insertCell(1).innerText = client.contact;
      row.insertCell(2).innerText = client.joinDate;
      row.insertCell(3).innerText = client.debt;
      row.insertCell(4).innerText = client.savings;
      const actions = row.insertCell(5);
      actions.innerHTML = `<button class="action-btn" onclick="editClient(${index})">Edit</button>
                           <button class="action-btn" onclick="deleteClient(${index})">Delete</button>`;
    });
    updateDashboard();
  }

  function saveClients() {
    localStorage.setItem('clients', JSON.stringify(clients));
    renderClients();
  }

  clientForm.addEventListener('submit', function(e) {
    e.preventDefault();
    const clientIndex = document.getElementById('clientIndex').value;
    const newClient = {
      name: document.getElementById('name').value,
      contact: document.getElementById('contact').value,
      joinDate: document.getElementById('joinDate').value,
      debt: parseFloat(document.getElementById('debt').value),
      savings: parseFloat(document.getElementById('savings').value)
    };
    if (clientIndex === '') clients.push(newClient);
    else clients[clientIndex] = newClient;
    clientForm.reset();
    document.getElementById('clientIndex').value = '';
    saveClients();
  });

  function editClient(index) {
    const client = clients[index];
    document.getElementById('name').value = client.name;
    document.getElementById('contact').value = client.contact;
    document.getElementById('joinDate').value = client.joinDate;
    document.getElementById('debt').value = client.debt;
    document.getElementById('savings').value = client.savings;
    document.getElementById('clientIndex').value = index;
  }

  function deleteClient(index) {
    if(confirm('Are you sure you want to delete this client?')) {
      clients.splice(index, 1);
      saveClients();
    }
  }

  // ---- APPLICATION MANAGEMENT ----
  let applications = JSON.parse(localStorage.getItem('applications')) || [];
  const appForm = document.getElementById('applicationForm');
  const appTable = document.getElementById('applicationsTable').getElementsByTagName('tbody')[0];

  function renderApplications() {
    appTable.innerHTML = '';
    applications.forEach((app, index) => {
      const row = appTable.insertRow();
      row.insertCell(0).innerText = app.name;
      row.insertCell(1).innerText = app.contact;
      row.insertCell(2).innerText = app.email;
      row.insertCell(3).innerText = app.reason;
      const actions = row.insertCell(4);
      actions.innerHTML = `<button class="action-btn" onclick="approveApplication(${index})">Approve</button>
                           <button class="action-btn" onclick="rejectApplication(${index})">Reject</button>`;
    });
    updateDashboard();
  }

  function saveApplications() {
    localStorage.setItem('applications', JSON.stringify(applications));
    renderApplications();
  }

  appForm.addEventListener('submit', function(e) {
    e.preventDefault();
    const newApp = {
      name: document.getElementById('appName').value,
      contact: document.getElementById('appContact').value,
      email: document.getElementById('appEmail').value,
      reason: document.getElementById('appReason').value
    };
    applications.push(newApp);
    appForm.reset();
    saveApplications();
  });

  function approveApplication(index) {
    const app = applications[index];
    const today = new Date().toISOString().split('T')[0];
    clients.push({ name: app.name, contact: app.contact, joinDate: today, debt:0, savings:0 });
    applications.splice(index, 1);
    saveClients();
    saveApplications();
  }

  function rejectApplication(index) {
    if(confirm('Reject this application?')) {
      applications.splice(index,1);
      saveApplications();
    }
  }

  function updateDashboard() {
    document.getElementById('totalClients').innerText = 'Total Clients: ' + clients.length;
    const totalDebt = clients.reduce((sum,c)=>sum+c.debt,0);
    document.getElementById('totalDebt').innerText = 'Total Debt: NPR ' + totalDebt;
    const totalSavings = clients.reduce((sum,c)=>sum+c.savings,0);
    document.getElementById('totalSavings').innerText = 'Total Savings: NPR ' + totalSavings;
    document.getElementById('pendingApps').innerText = 'Pending Applications: ' + applications.length;
  }

  renderClients();
  renderApplications();
</script>

<footer>
  &copy; 2025 Ektabinimayastha. All Rights Reserved.
</footer>

</body>
</html>
