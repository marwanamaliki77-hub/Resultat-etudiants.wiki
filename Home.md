Welcome to the Resultat-etudiants wiki!
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Administration - Publication des Résultats</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { background: linear-gradient(135deg, #2c3e50 0%, #3498db 100%); min-height: 100vh; padding: 20px; }
        .container { max-width: 1000px; margin: 0 auto; background: white; border-radius: 12px; box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3); overflow: hidden; }
        header { background: linear-gradient(135deg, #e74c3c 0%, #c0392b 100%); color: white; padding: 30px; text-align: center; }
        h1 { font-size: 2.5em; margin-bottom: 10px; }
        .admin-section { padding: 30px; }
        .upload-area { border: 3px dashed #3498db; border-radius: 10px; padding: 40px; text-align: center; margin-bottom: 30px; background: #f8f9fa; transition: all 0.3s; }
        .upload-area:hover { border-color: #2980b9; background: #e8f4fc; }
        .upload-icon { font-size: 60px; color: #3498db; margin-bottom: 20px; }
        .file-input { display: none; }
        .file-label { display: inline-block; padding: 15px 30px; background: linear-gradient(135deg, #3498db 0%, #2980b9 100%); color: white; border-radius: 8px; cursor: pointer; font-size: 18px; font-weight: 600; transition: all 0.3s; }
        .file-label:hover { transform: translateY(-3px); box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2); }
        .file-name { margin-top: 15px; font-size: 16px; color: #27ae60; font-weight: 500; }
        .preview-section { margin-top: 30px; }
        .preview-title { font-size: 1.5em; color: #2c3e50; margin-bottom: 20px; border-bottom: 2px solid #ecf0f1; padding-bottom: 10px; }
        table { width: 100%; border-collapse: collapse; margin-bottom: 20px; }
        th, td { padding: 12px 15px; text-align: left; border-bottom: 1px solid #ecf0f1; }
        th { background: #34495e; color: white; font-weight: 600; }
        tr:hover { background: #f8f9fa; }
        .action-buttons { display: flex; gap: 15px; margin-top: 30px; }
        .btn { padding: 15px 30px; border: none; border-radius: 8px; font-size: 16px; font-weight: 600; cursor: pointer; transition: all 0.3s; flex: 1; }
        .btn-primary { background: linear-gradient(135deg, #27ae60 0%, #229954 100%); color: white; }
        .btn-secondary { background: linear-gradient(135deg, #95a5a6 0%, #7f8c8d 100%); color: white; }
        .btn:hover { transform: translateY(-2px); box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2); }
        .status-message { padding: 15px; border-radius: 8px; margin-top: 20px; text-align: center; font-weight: 500; display: none; }
        .success { background: #d4edda; color: #155724; border: 1px solid #c3e6cb; }
        .error { background: #f8d7da; color: #721c24; border: 1px solid #f5c6cb; }
        .share-link { margin-top: 20px; padding: 20px; background: #e8f4fc; border-radius: 8px; border-left: 4px solid #3498db; display: none; }
        .share-link h3 { color: #2c3e50; margin-bottom: 10px; }
        .link-box { background: white; padding: 15px; border-radius: 6px; border: 1px solid #bdc3c7; font-family: monospace; word-break: break-all; margin: 10px 0; }
        .instructions { background: #fff3cd; border: 1px solid #ffeaa7; border-radius: 8px; padding: 20px; margin-bottom: 30px; }
        .instructions h3 { color: #856404; margin-bottom: 10px; }
        .instructions ul { padding-left: 20px; color: #856404; }
        .instructions li { margin-bottom: 8px; }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🏫 Administration des Résultats</h1>
            <p class="subtitle">Publiez les résultats des étudiants en ligne</p>
        </header>
        
        <div class="admin-section">
            <div class="instructions">
                <h3>📋 Instructions pour l'administration</h3>
                <ul>
                    <li>Téléchargez votre fichier Excel avec les résultats</li>
                    <li>Vérifiez l'aperçu des données</li>
                    <li>Publiez les résultats pour les rendre accessibles aux étudiants</li>
                    <li>Partagez le lien généré avec vos étudiants</li>
                </ul>
            </div>
            
            <div class="upload-area">
                <div class="upload-icon">📤</div>
                <h2>Importer le fichier Excel</h2>
                <p style="margin: 15px 0; color: #666;">Format attendu: Matricule, Nom, Prénom, Date de naissance, Filière, Niveau, Moyenne, Statut, Résultat, Contact</p>
                <input type="file" id="fileInput" class="file-input" accept=".xlsx, .xls">
                <label for="fileInput" class="file-label">Choisir le fichier Excel</label>
                <div id="fileName" class="file-name"></div>
            </div>
            
            <div id="statusMessage" class="status-message"></div>
            
            <div class="preview-section">
                <h3 class="preview-title">Aperçu des données (5 premières lignes)</h3>
                <div id="dataPreview"></div>
            </div>
            
            <div class="action-buttons">
                <button class="btn btn-primary" onclick="publishResults()">📢 Publier les résultats</button>
                <button class="btn btn-secondary" onclick="clearData()">🗑️ Effacer les données</button>
            </div>
            
            <div id="shareSection" class="share-link">
                <h3>✅ Résultats publiés avec succès !</h3>
                <p>Partagez ce lien avec vos étudiants :</p>
                <div id="studentLink" class="link-box"></div>
                <p><strong>Nombre d'étudiants publiés :</strong> <span id="studentCount">0</span></p>
                <button class="btn btn-primary" onclick="copyLink()">📋 Copier le lien</button>
                <button class="btn btn-secondary" onclick="testStudentPage()">🧪 Tester la page étudiants</button>
            </div>
        </div>
    </div>

    <script>
        let studentsData = [];
        
        document.getElementById('fileInput').addEventListener('change', function(e) {
            const file = e.target.files[0];
            if (!file) return;
            
            document.getElementById('fileName').textContent = `Fichier sélectionné: ${file.name}`;
            
            const reader = new FileReader();
            reader.onload = function(e) {
                const data = new Uint8Array(e.target.result);
                const workbook = XLSX.read(data, { type: 'array' });
                const firstSheet = workbook.Sheets[workbook.SheetNames[0]];
                const jsonData = XLSX.utils.sheet_to_json(firstSheet, { header: 1 });
                
                if (jsonData.length > 1) {
                    processExcelData(jsonData);
                    showStatus(`✅ ${studentsData.length} étudiants chargés avec succès`, 'success');
                    showDataPreview();
                } else {
                    showStatus('❌ Le fichier ne contient pas de données valides', 'error');
                }
            };
            reader.readAsArrayBuffer(file);
        });
        
        function processExcelData(jsonData) {
            studentsData = [];
            for (let i = 1; i < jsonData.length; i++) {
                const row = jsonData[i];
                if (row && row.length >= 2) {
                    const student = {
                        matricule: row[0] || '',
                        nom: row[1] || '',
                        prenom: row[2] || '',
                        naissance: row[3] || '',
                        filiere: row[4] || '',
                        niveau: row[5] || '',
                        moyenne: row[6] || '',
                        statut: row[7] || '',
                        resultat: row[8] || '',
                        contact: row[9] || ''
                    };
                    studentsData.push(student);
                }
            }
        }
        
        function showDataPreview() {
            const preview = document.getElementById('dataPreview');
            if (studentsData.length === 0) {
                preview.innerHTML = '<p style="color: #666; text-align: center;">Aucune donnée à afficher</p>';
                return;
            }
            
            let html = '<table>';
            html += '<tr><th>Matricule</th><th>Nom</th><th>Prénom</th><th>Filière</th><th>Moyenne</th><th>Résultat</th></tr>';
            
            const previewCount = Math.min(5, studentsData.length);
            for (let i = 0; i < previewCount; i++) {
                const student = studentsData[i];
                html += `
                    <tr>
                        <td>${student.matricule}</td>
                        <td>${student.nom}</td>
                        <td>${student.prenom}</td>
                        <td>${student.filiere}</td>
                        <td>${student.moyenne}</td>
                        <td>${student.resultat}</td>
                    </tr>
                `;
            }
            html += '</table>';
            preview.innerHTML = html;
        }
        
        function publishResults() {
            if (studentsData.length === 0) {
                showStatus('❌ Veuillez d\'abord importer un fichier Excel', 'error');
                return;
            }
            
            const publicationId = 'results_' + Date.now();
            const publicationData = {
                id: publicationId,
                timestamp: new Date().toLocaleString(),
                data: studentsData
            };
            
            localStorage.setItem(publicationId, JSON.stringify(publicationData));
            
            const studentPageUrl = window.location.href.replace('admin.html', 'students.html') + '?data=' + publicationId;
            document.getElementById('studentLink').textContent = studentPageUrl;
            document.getElementById('studentCount').textContent = studentsData.length;
            document.getElementById('shareSection').style.display = 'block';
            
            showStatus(`✅ Résultats publiés ! ${studentsData.length} étudiants sont maintenant accessibles`, 'success');
        }
        
        function clearData() {
            studentsData = [];
            document.getElementById('fileInput').value = '';
            document.getElementById('fileName').textContent = '';
            document.getElementById('dataPreview').innerHTML = '';
            document.getElementById('shareSection').style.display = 'none';
            showStatus('🗑️ Données effacées', 'success');
        }
        
        function copyLink() {
            const linkText = document.getElementById('studentLink').textContent;
            navigator.clipboard.writeText(linkText).then(() => {
                showStatus('📋 Lien copié dans le presse-papier !', 'success');
            });
        }
        
        function testStudentPage() {
            const link = document.getElementById('studentLink').textContent;
            window.open(link, '_blank');
        }
        
        function showStatus(message, type) {
            const statusElement = document.getElementById('statusMessage');
            statusElement.textContent = message;
            statusElement.className = 'status-message ' + type;
            statusElement.style.display = 'block';
            
            setTimeout(() => {
                statusElement.style.display = 'none';
            }, 5000);
        }
    </script>
</body>
</html>