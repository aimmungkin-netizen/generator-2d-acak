<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>Generator Angka Acak</title>
<style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .box { border: 1px solid #999; padding: 10px; margin: 10px 0; width: 300px; }
    .row { display: flex; align-items: center; gap: 10px; }
    textarea { width: 300px; height: 80px; }
    #sortBox { width: 320px; height: 120px; }
</style>
</head>
<body>
<h2>Generator Angka Acak (50 angka → 5 kotak)</h2>
<button onclick="generateNumbers()">Generate</button>
<div id="result"></div>

<hr>
<h2>Penyortir</h2>
<textarea id="sortBox" placeholder="Masukkan angka format 00*01*..."></textarea><br>
<button onclick="processSort()">Proses</button>
<div class="row">
    <div class="box" id="sortResult"></div>
    <button onclick="copySort()">Salin</button>
</div>

<script>
function randNumbers(total) {
    const nums = new Set();
    while (nums.size < total) {
        nums.add(String(Math.floor(Math.random() * 100)).padStart(2, '0'));
    }
    return Array.from(nums);
}

function generateNumbers() {
    const container = document.getElementById('result');
    container.innerHTML = '';

    const numbers = randNumbers(50);

    for (let i = 0; i < 5; i++) {
        const group = numbers.slice(i * 10, i * 10 + 10);
        const text = group.join('*');

        const div = document.createElement('div');
        div.className = 'row';
        div.innerHTML = `
            <div class='box'>${text}</div>
            <button onclick="copyText('${text}')">Salin</button>
        `;
        container.appendChild(div);
    }
}

function copyText(txt) {
    navigator.clipboard.writeText(txt);
}

function processSort() {
    const txt = document.getElementById('sortBox').value.trim();
    if (!txt) return alert('Textbox masih kosong');

    const raw = txt.split('*').map(x => x.trim()).filter(x => x !== '');
    const unique = Array.from(new Set(raw));

    if (unique.length < 10) {
        alert('Isi kurang dari 10 angka unik');
        return;
    }

    // ambil 10 acak
    const result = [];
    while (result.length < 10) {
        const pick = unique[Math.floor(Math.random() * unique.length)];
        if (!result.includes(pick)) result.push(pick);
    }

    document.getElementById('sortResult').innerHTML = result.join('*');
}

function copySort() {
    const txt = document.getElementById('sortResult').innerText;
    navigator.clipboard.writeText(txt);
}
</script>
</body>
</html>
