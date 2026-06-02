<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Iksan Block Blast - Bom Meledak! Puzzle Challenge</title>
    <style>
        * {
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background: linear-gradient(145deg, #1a2a3a 0%, #0f1a24 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            font-family: 'Segoe UI', 'Courier New', 'Press Start 2P', monospace;
            margin: 0;
            padding: 20px;
        }

        .game-wrapper {
            background: #0f212e;
            border-radius: 48px;
            padding: 20px 24px 28px;
            box-shadow: 0 25px 40px rgba(0,0,0,0.5), inset 0 1px 2px rgba(255,255,255,0.1);
        }

        .game-container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
            align-items: flex-start;
        }

        .grid-area {
            background: #1e3a4a;
            padding: 12px;
            border-radius: 32px;
            box-shadow: inset 0 0 0 2px #3f7f8f, 0 10px 20px rgba(0,0,0,0.3);
        }

        canvas#boardCanvas {
            background: #243b44;
            border-radius: 24px;
            display: block;
            margin: 0 auto;
            box-shadow: 0 5px 0 #0a1a1f;
            cursor: pointer;
        }

        .panel {
            background: #102b33d9;
            backdrop-filter: blur(8px);
            border-radius: 32px;
            padding: 18px 20px;
            min-width: 240px;
            display: flex;
            flex-direction: column;
            gap: 20px;
            align-items: center;
            box-shadow: 0 10px 20px rgba(0,0,0,0.4);
            border: 1px solid #5fa3b0;
        }

        .score-card {
            background: #010f15;
            padding: 12px 20px;
            border-radius: 40px;
            text-align: center;
            width: 100%;
        }

        .score-card h3 {
            margin: 0;
            color: #ffdf80;
            font-size: 1rem;
            letter-spacing: 2px;
        }

        .score-card .score-value {
            font-size: 3rem;
            font-weight: bold;
            color: #f7c56e;
            text-shadow: 3px 3px 0 #7a4f1a;
            font-family: monospace;
        }

        .bomb-warning {
            background: #2d1111;
            border-radius: 30px;
            padding: 6px 12px;
            font-weight: bold;
            color: #ff9f6e;
            font-size: 0.8rem;
            text-align: center;
        }

        .blocks-preview {
            background: #0d2c27;
            border-radius: 28px;
            padding: 15px;
            text-align: center;
            width: 100%;
        }

        .blocks-preview p {
            margin: 0 0 12px 0;
            color: #bde5f0;
            font-weight: bold;
        }

        .preview-canvas-container {
            display: flex;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
        }

        .preview-item {
            background: #1b4a47;
            border-radius: 20px;
            padding: 8px;
            cursor: pointer;
            transition: 0.1s linear;
            border: 2px solid #7ab3bb;
        }

        .preview-item.active {
            background: #3d836b;
            border: 3px solid #ffd966;
            transform: scale(1.02);
            box-shadow: 0 0 0 2px #ffbf40;
        }

        canvas.previewCanvas {
            background: #1f4c4a;
            border-radius: 12px;
            display: block;
        }

        .control-buttons {
            display: flex;
            gap: 14px;
            justify-content: center;
            margin-top: 10px;
            flex-wrap: wrap;
        }

        button {
            background: #f4bc6e;
            border: none;
            font-size: 1.4rem;
            font-weight: bold;
            font-family: monospace;
            padding: 8px 18px;
            border-radius: 60px;
            box-shadow: 0 5px 0 #8b5a2b;
            cursor: pointer;
            transition: 0.05s linear;
            color: #2c1c08;
            min-width: 70px;
        }

        button:active {
            transform: translateY(3px);
            box-shadow: 0 2px 0 #8b5a2b;
        }

        .reset-btn {
            background: #e07c4c;
            color: white;
            box-shadow: 0 5px 0 #8b3c1a;
        }

        .status-text {
            background: #00000099;
            border-radius: 50px;
            padding: 8px 18px;
            font-weight: bold;
            color: #eaffb2;
            text-align: center;
            font-size: 0.9rem;
        }

        @media (max-width: 750px) {
            .game-container { flex-direction: column; align-items: center; }
            .panel { width: 90%; }
            .score-value { font-size: 2.2rem; }
        }
    </style>
</head>
<body>
<div class="game-wrapper">
    <div class="game-container">
        <div class="grid-area">
            <canvas id="boardCanvas" width="400" height="400"></canvas>
        </div>
        <div class="panel">
            <div class="score-card">
                <h3>💣 IK-SAN BLAST 💣</h3>
                <div class="score-value" id="scoreDisplay">0</div>
            </div>
            <div class="bomb-warning">
                💣⚠️ HATI-HATI BOM! kena bom = GAME OVER ⚠️💣
            </div>
            <div class="blocks-preview">
                <p>📦 PILIH BLOK 📦</p>
                <div id="previewContainer" class="preview-canvas-container"></div>
                <div class="control-buttons">
                    <button id="rotateBtn">🔄 ROTASI</button>
                    <button id="resetGameBtn" class="reset-btn">💥 RESET GAME</button>
                </div>
            </div>
            <div class="status-text" id="gameStatusMsg">▶ TARUH BLOK, JAUHI BOM! ◀</div>
            <div style="font-size:11px; text-align:center; color:#c9e9ff;">⭐ IKSAN BLAST ⭐ | Hapus baris/kolom & hindari bom!</div>
        </div>
    </div>
</div>

<script>
    (function(){
        // ----- KONFIGURASI GRID (seperti Block blast) -----
        const GRID_SIZE = 8;       // 8x8 grid
        const CELL_SIZE = 50;      // 400/8
        let grid = Array(GRID_SIZE).fill().map(() => Array(GRID_SIZE).fill(0)); // 0 = kosong, 1 = block, -1 = BOM (berbahaya)
        
        // skor
        let currentScore = 0;
        
        // daftar blok yang tersedia (bentuk)
        const blockLibrary = [
            {   // blok 2x2 persegi
                shape: [[1,1],
                        [1,1]],
                name: "Square"
            },
            {   // blok I 3x1
                shape: [[1,1,1]],
                name: "I3"
            },
            {   // blok L kecil 2x2 kurang 1
                shape: [[1,0],
                        [1,1]],
                name: "L"
            },
            {   // blok garis 2x1
                shape: [[1,1]],
                name: "Domino"
            },
            {   // blok sudut 3 bentuk ( kecil T )
                shape: [[0,1,0],
                        [1,1,1]],
                name: "T"
            },
            {   // bentuk tambahan zigzag
                shape: [[1,1,0],
                        [0,1,1]],
                name: "Zig"
            }
        ];
        
        // daftar blok yang aktif (3 pilihan)
        let activeBlocks = [];  // menyimpan objek {shape, name, indexLib}
        let selectedBlockIdx = 0;   // index ke-0/1/2
        
        // status game
        let gameOverFlag = false;
        
        // BOM: posisi bom di grid (menyimpan koordinat bom aktif)
        let bombCells = []; // array {row, col}
        
        // setiap kali pemain memasang blok, ada kemungkinan bom baru muncul (makin seru)
        // tapi agar tidak brutal, bom muncul secara terkontrol: setelah setiap 2-3 placement, bom akan muncul di cell kosong.
        let placementCounter = 0;
        const BOMB_SPAWN_INTERVAL = 2; // setiap 2 placement, munculkan 1 bom di tempat acak (jika masih ada ruang)
        
        // canvas element
        const boardCanvas = document.getElementById('boardCanvas');
        const ctx = boardCanvas.getContext('2d');
        
        // DOM elements
        const scoreSpan = document.getElementById('scoreDisplay');
        const statusMsgDiv = document.getElementById('gameStatusMsg');
        const previewContainer = document.getElementById('previewContainer');
        
        // ----- Helper untuk memilih 3 blok acak dari library (tanpa duplikat bentuk bebas)
        function getRandomBlocks(count) {
            let shuffled = [...blockLibrary];
            for (let i = shuffled.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
            }
            return shuffled.slice(0, count).map(block => ({
                shape: block.shape.map(row => [...row]), // deep copy
                name: block.name,
                originalShape: block.shape
            }));
        }
        
        // refresh 3 blok baru (setelah digunakan / reset)
        function refreshBlocks() {
            activeBlocks = getRandomBlocks(3);
            selectedBlockIdx = 0;
            renderPreviews();
        }
        
        // Fungsi untuk mengecek apakah ada bom di posisi tertentu
        function isBombAt(row, col) {
            return grid[row][col] === -1;
        }
        
        // Generate bom baru di posisi kosong (nilai 0) secara acak, hindari bentrok dengan blok terpasang
        function spawnRandomBomb() {
            let emptyCells = [];
            for (let i = 0; i < GRID_SIZE; i++) {
                for (let j = 0; j < GRID_SIZE; j++) {
                    if (grid[i][j] === 0) emptyCells.push({row: i, col: j});
                }
            }
            if (emptyCells.length === 0) return false;
            const rand = Math.floor(Math.random() * emptyCells.length);
            const {row, col} = emptyCells[rand];
            grid[row][col] = -1;  // tempatkan bom
            bombCells.push({row, col});
            return true;
        }
        
        // Hapus semua bom yang ada di grid (untuk reset, dan untuk keamanan saat game over)
        function clearAllBombs() {
            for (let b of bombCells) {
                if (grid[b.row] && grid[b.row][b.col] === -1) grid[b.row][b.col] = 0;
            }
            bombCells = [];
        }
        
        // fungsi untuk mengecek apakah blok bisa diletakkan di posisi (row, col) - perhatikan bom tidak boleh tertimpa (bom gak bisa ditindih)
        // Bom dianggap sebagai sel "terlarang" (tidak bisa ditempati blok), jika terkena bom langsung game over!
        // Tapi di penempatan, blok tidak boleh menimpa bom. Jika terkena bom saat peletakan -> GAME OVER instan.
        function canPlaceBlock(blockShape, row, col, checkBombImmediately = true) {
            const rows = blockShape.length;
            const cols = blockShape[0].length;
            if (row + rows > GRID_SIZE || col + cols > GRID_SIZE) return false;
            for (let r = 0; r < rows; r++) {
                for (let c = 0; c < cols; c++) {
                    if (blockShape[r][c] !== 0) {
                        const targetRow = row + r;
                        const targetCol = col + c;
                        if (grid[targetRow][targetCol] === -1) {
                            if (checkBombImmediately) return false; // tidak boleh menempati bom, karena bom meledak
                            else return false;
                        }
                        if (grid[targetRow][targetCol] !== 0) return false;
                    }
                }
            }
            return true;
        }
        
        // fungsi untuk membersihkan baris & kolom penuh setelah placement, serta bom yang ada di baris/kolom terhapus ikut hilang (bom pun ikut hancur jika baris/kolom full)
        function clearRowsAndColumns() {
            let cleared = false;
            let rowsToClear = [];
            for (let i = 0; i < GRID_SIZE; i++) {
                let full = true;
                for (let j = 0; j < GRID_SIZE; j++) {
                    if (grid[i][j] === 0) { full = false; break; }
                }
                if (full) rowsToClear.push(i);
            }
            let colsToClear = [];
            for (let j = 0; j < GRID_SIZE; j++) {
                let full = true;
                for (let i = 0; i < GRID_SIZE; i++) {
                    if (grid[i][j] === 0) { full = false; break; }
                }
                if (full) colsToClear.push(j);
            }
            
            // hapus baris & kolom, termasuk bom ikut terhapus
            for (let r of rowsToClear) {
                for (let c = 0; c < GRID_SIZE; c++) {
                    if (grid[r][c] === -1) {
                        // hapus dari array bombCells
                        bombCells = bombCells.filter(b => !(b.row === r && b.col === c));
                    }
                    grid[r][c] = 0;
                }
                cleared = true;
            }
            for (let c of colsToClear) {
                for (let r = 0; r < GRID_SIZE; r++) {
                    if (grid[r][c] === -1) {
                        bombCells = bombCells.filter(b => !(b.row === r && b.col === c));
                    }
                    grid[r][c] = 0;
                }
                cleared = true;
            }
            return { cleared, rowsCleared: rowsToClear.length, colsCleared: colsToClear.length };
        }
        
        // Tempatkan blok, lalu cek bom, jika blok mengenai bom langsung game over.
        function placeBlock(blockShape, row, col) {
            // Cek bentrok dengan bom (tidak boleh menimpa bom)
            if (!canPlaceBlock(blockShape, row, col, true)) {
                // cek apakah karena ada bom?
                for (let r = 0; r < blockShape.length; r++) {
                    for (let c = 0; c < blockShape[0].length; c++) {
                        if (blockShape[r][c] !== 0) {
                            const targetRow = row + r;
                            const targetCol = col + c;
                            if (grid[targetRow][targetCol] === -1) {
                                gameOver("BOM LEDAK! BLOK MENEMPATI BOM 💣");
                                return false;
                            }
                        }
                    }
                }
                gameOver("POSISI TABRAK / BLOK TIDAK SAH");
                return false;
            }
            
            // letakkan blok
            const rows = blockShape.length;
            const cols = blockShape[0].length;
            for (let r = 0; r < rows; r++) {
                for (let c = 0; c < cols; c++) {
                    if (blockShape[r][c] === 1) {
                        const targetRow = row + r;
                        const targetCol = col + c;
                        if (grid[targetRow][targetCol] === -1) {
                            gameOver("BOM MELEDAK KARENA BLOK MENIMPA BOM");
                            return false;
                        }
                        grid[targetRow][targetCol] = 1;
                    }
                }
            }
            
            // Hitung skor penempatan (per sel)
            let totalPlacedCells = 0;
            for (let r = 0; r < rows; r++) {
                for (let c = 0; c < cols; c++) {
                    if (blockShape[r][c] === 1) totalPlacedCells++;
                }
            }
            let addScore = totalPlacedCells * 15;
            
            // proses penghapusan baris & kolom setelah placement
            const { rowsCleared, colsCleared } = clearRowsAndColumns();
            if (rowsCleared > 0) addScore += rowsCleared * 100;
            if (colsCleared > 0) addScore += colsCleared * 100;
            
            currentScore += addScore;
            updateScoreUI();
            
            // Setelah placement, munculkan bom secara periodik (setiap BOMB_SPAWN_INTERVAL kali placement)
            placementCounter++;
            if (placementCounter >= BOMB_SPAWN_INTERVAL) {
                placementCounter = 0;
                // spawn bom di cell kosong (jika ada)
                const spawned = spawnRandomBomb();
                if (spawned) {
                    statusMsgDiv.innerText = "💣 WASPADA! BOM BARU MUNCUL 💣";
                    setTimeout(() => { if(!gameOverFlag) statusMsgDiv.innerText = "⭐ TEMPATKAN BLOK DENGAN HATI-HATI ⭐"; }, 1200);
                }
            }
            
            // cek setelah bom muncul dan pergerakan, apakah pemain selamat? (belum game over)
            // cek apakah ada blok yang menyentuh bom? tidak, karena bom di cell terpisah, tetapi tidak menyebabkan langsung.
            // Namun jika setelah placement dan tidak ada gerakan -> game over
            if (!isAnyMovePossible()) {
                gameOver("TIDAK ADA LANGKAH LAGI! GAME OVER");
                return true;
            }
            
            // hapus block yang digunakan dari activeBlocks
            activeBlocks.splice(selectedBlockIdx, 1);
            if (activeBlocks.length === 0) {
                refreshBlocks();
            } else {
                if (selectedBlockIdx >= activeBlocks.length) selectedBlockIdx = 0;
                renderPreviews();
            }
            
            // cek lagi langkah setelah ganti blok
            if (!isAnyMovePossible() && !gameOverFlag) {
                gameOver("TIDAK ADA LANGKAH! GAME OVER");
            } else {
                if(!gameOverFlag) statusMsgDiv.innerText = "✅ BLOK TERPASANG! ✅";
                setTimeout(() => { if(!gameOverFlag && statusMsgDiv.innerText.includes("TERPASANG")) statusMsgDiv.innerText = "⭐ TARUH BLOK, JAUHI BOM! ⭐"; }, 800);
            }
            
            renderBoard();
            return true;
        }
        
        // Game Over dengan pesan
        function gameOver(reasonMsg) {
            if (gameOverFlag) return;
            gameOverFlag = true;
            statusMsgDiv.innerText = `💀 GAME OVER! ${reasonMsg} 💀`;
            statusMsgDiv.style.color = "#ffaa88";
            renderBoard();
        }
        
        // Cek apakah masih ada kemungkinan meletakkan salah satu blok di grid (menghindari bom)
        function isAnyMovePossible() {
            for (let blkIdx = 0; blkIdx < activeBlocks.length; blkIdx++) {
                const shape = activeBlocks[blkIdx].shape;
                for (let row = 0; row < GRID_SIZE; row++) {
                    for (let col = 0; col < GRID_SIZE; col++) {
                        if (canPlaceBlock(shape, row, col, true)) return true;
                    }
                }
            }
            return false;
        }
        
        // reset game sepenuhnya
        function resetGame() {
            // kosongkan grid
            grid = Array(GRID_SIZE).fill().map(() => Array(GRID_SIZE).fill(0));
            clearAllBombs();   // hapus bom dari memori
            currentScore = 0;
            gameOverFlag = false;
            placementCounter = 0;
            updateScoreUI();
            refreshBlocks();   // ambil 3 blok baru
            selectedBlockIdx = 0;
            // spawn bom awal agar seru (2 bom di awal)
            spawnRandomBomb();
            spawnRandomBomb();
            statusMsgDiv.innerText = "✨ GAME RESET! HINDARI BOM! ✨";
            statusMsgDiv.style.color = "#d4ffb0";
            setTimeout(() => {
                if(!gameOverFlag) statusMsgDiv.innerText = "⭐ TARUH BLOK TANPA MENIMPA BOM ⭐";
      
