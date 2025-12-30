# Blox
 Pour la value
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Blox Fruits - Valeur des Fruits</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');

  body {
    font-family: 'Press Start 2P', cursive;
    background: url('https://i.imgur.com/yourBackgroundImage.jpg') no-repeat center center fixed;
    background-size: cover;
    margin: 0;
    padding: 0;
    color: #fff;
  }

  header {
    background: rgba(0,0,0,0.7);
    padding: 30px;
    text-align: center;
    font-size: 2.5em;
    color: #ffcc00;
    text-shadow: 2px 2px 8px #000;
    letter-spacing: 2px;
  }

  main {
    padding: 20px;
    max-width: 1000px;
    margin: auto;
    backdrop-filter: blur(8px);
    background: rgba(0,0,0,0.5);
    border-radius: 15px;
  }

  input, select {
    width: 48%;
    padding: 10px;
    margin: 10px 1%;
    border-radius: 5px;
    border: none;
    font-family: inherit;
    font-size: 0.8em;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 20px;
  }

  th, td {
    padding: 12px;
    text-align: left;
    border-bottom: 1px solid #444;
    transition: background 0.3s, transform 0.2s;
  }

  th {
    background-color: rgba(30,30,30,0.9);
    cursor: pointer;
  }

  tr:hover {
    background-color: rgba(255,255,255,0.1);
    transform: scale(1.02);
  }

  img {
    width: 50px;
    height: 50px;
    border-radius: 5px;
    vertical-align: middle;
    margin-right: 10px;
    transition: transform 0.3s;
  }

  img:hover {
    transform: rotate(15deg) scale(1.1);
  }

  .rare { color: #ff4d4d; font-weight: bold; }
  .epic { color: #ffcc00; font-weight: bold; text-shadow: 0 0 8px #ffcc00; }
  .legendary { color: #00e5ff; font-weight: bold; text-shadow: 0 0 12px #00e5ff; }
</style>
</head>
<body>

<header>Blox Fruits - Valeur des Fruits</header>

<main>
  <input type="text" id="searchInput" placeholder="Rechercher un fruit...">
  <select id="typeFilter">
    <option value="all">Tous les types</option>
    <option value="Combat">Combat</option>
    <option value="Défense">Défense</option>
    <option value="Soutien">Soutien</option>
  </select>

  <table id="fruitsTable">
    <thead>
      <tr>
        <th onclick="sortTable(0)">Fruit ⬍</th>
        <th onclick="sortTable(1)">Type ⬍</th>
        <th onclick="sortTable(2)">Valeur ⬍</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><img src="https://i.imgur.com/abcd123.png" alt="Gomu Gomu">Gomu Gomu</td>
        <td>Combat</td>
        <td class="rare">1,200,000 Beli</td>
      </tr>
      <tr>
        <td><img src="https://i.imgur.com/abcd124.png" alt="Mera Mera">Mera Mera</td>
        <td>Combat</td>
        <td class="epic">1,500,000 Beli</td>
      </tr>
      <tr>
        <td><img src="https://i.imgur.com/abcd125.png" alt="Hie Hie">Hie Hie</td>
        <td>Défense</td>
        <td class="epic">1,400,000 Beli</td>
      </tr>
      <tr>
        <td><img src="https://i.imgur.com/abcd126.png" alt="Ope Ope">Ope Ope</td>
        <td>Soutien</td>
        <td class="legendary">2,000,000 Beli</td>
      </tr>
    </tbody>
  </table>
</main>

<script>
  const searchInput = document.getElementById('searchInput');
  const typeFilter = document.getElementById('typeFilter');
  const table = document.getElementById('fruitsTable').getElementsByTagName('tbody')[0];

  function filterTable() {
    const filterText = searchInput.value.toLowerCase();
    const filterType = typeFilter.value;
    const rows = table.getElementsByTagName('tr');

    for (let i = 0; i < rows.length; i++) {
      const cells = rows[i].getElementsByTagName('td');
      const fruitName = cells[0].textContent.toLowerCase();
      const fruitType = cells[1].textContent;

      if (fruitName.includes(filterText) && (filterType === 'all' || fruitType === filterType)) {
        rows[i].style.display = '';
      } else {
        rows[i].style.display = 'none';
      }
    }
  }

  searchInput.addEventListener('keyup', filterTable);
  typeFilter.addEventListener('change', filterTable);

  function sortTable(n) {
    let switching = true;
    const tableElement = document.getElementById("fruitsTable");
    let dir = "asc";
    let switchcount = 0;

    while (switching) {
      switching = false;
      const rows = tableElement.rows;

      for (let i = 1; i < (rows.length - 1); i++) {
        let shouldSwitch = false;
        const x = rows[i].getElementsByTagName("TD")[n];
        const y = rows[i + 1].getElementsByTagName("TD")[n];

        let xContent = x.textContent || x.innerText;
        let yContent = y.textContent || y.innerText;

        if(n === 2){
          xContent = parseInt(xContent.replace(/[^0-9]/g, ""));
          yContent = parseInt(yContent.replace(/[^0-9]/g, ""));
        }

        if (dir === "asc") {
          if (xContent > yContent) { shouldSwitch = true; break; }
        } else {
          if (xContent < yContent) { shouldSwitch = true; break; }
        }
      }

      if (shouldSwitch) {
        rows[i].parentNode.insertBefore(rows[i + 1], rows[i]);
        switching = true;
        switchcount++;
      } else {
        if (switchcount === 0 && dir === "asc") {
          dir = "desc";
          switching = true;
        }
      }
    }
  }
</script>

</body>
</html>
