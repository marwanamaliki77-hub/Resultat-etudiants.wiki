<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Consultation des Résultats - Étudiants</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); min-height: 100vh; display: flex; justify-content: center; align-items: center; padding: 20px; }
        .container { background-color: white; border-radius: 12px; box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2); width: 100%; max-width: 500px; padding: 30px; }
        header { text-align: center; margin-bottom: 30px; }
        h1 { color: #333; margin-bottom: 10px; font-weight: 600; }
        .subtitle { color: #666; font-size: 16px; }
        .info-box { background: #e8f4fc; border-radius: 8px; padding: 15px; margin-bottom: 20px; border-left: 4px solid #3498db; }
        .info-box h3 { color: #2c3e50; margin-bottom: 8px; }
        .form-group { margin-bottom: 20px; }
        label { display: block; margin-bottom: 8px; font-weight: 500; color: #444; }
        input { width: 100%; padding: 12px 15px; border: 1px solid #ddd; border-radius: 6px; font-size: 16px; transition: all 0.3s; }
        input:focus { border-color: #4d90fe; box-shadow: 0 0 0 2px rgba(77, 144, 254, 0.2); outline: none; }
        button { width: 100%; padding: 14px; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; border: none; border-radius: 6px; font-size: 16px; font-weight: 600; cursor: pointer; transition: all 0.3s; }
        button:hover { transform: translateY(-2px); box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2); }
        .result-container { margin-top: 30px; padding: 20px; border-radius: 8px; background-color: #f8f9fa; display: none; }
        .result-title { font-weight: 600; margin-bottom: 15px; color: #333; text-align: center; }
        .result-item { display: flex; justify-content: space-between; padding: 10px 0; border-bottom: 1px solid #e9ecef; }
        .result-item:last-child { border-bottom: none; }
        .result-label { font-weight: 500; color: #555; width: 40%; }
        .result-value { font-weight: 600; color: #333; width: 60%; text-align: right; }
        .success { color: #28a745; }
        .warning { color: #ffc107; }
        .error { color: #dc3545; text-align: center; margin-top: 15px; font-weight: 500; display: none; }
        .footer { text-align: center; margin-top: 20px; color: #777; font-size: 14px; }
        .data-missing { background: #f8d7da; color: #721c24; padding: 15px; border-radius: 8px; text-align: center; margin-bottom: 20px; display: none; }
        .admin-link { text-align: center; margin-top: 15px; }
        .admin-link a { color: #3498db; text-decoration: none; font-weight: 500; }
        .admin-link a:hover { text-decoration: underline; }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🎓 Consultation des Résultats</h1>
            <p class="subtitle">Entrez vos informations pour consulter vos résultats</p>
        </header>
        
        <div id="dataMissing" class="data-missing">
            <p>📢 Aucun résultat n'est disponible pour le moment.</p>
            <p>Veuillez contacter l'administration pour plus d'informations.</p>
        </div>
        
        <div class="info-box">
            <h3>ℹ️ Comment consulter vos résultats</h3>
            <p>Utilisez votre <strong>matricule</strong> (ex: M2025-M-1) ou votre <strong>nom et prénom</strong></p>
        </div>
        
        <form id="resultForm">
            <div class="form-group">
                <label for="matricule">Matricule (ex: M2025-M-1)</label>
                <input type="text" id="matricule" placeholder="Ex: M2025-M-1">
            </div>
            
            <div style="text-align: center; margin: 15px 0; color: #666;">- OU -</div>
            
            <div class="form-group">
                <label for="nom">Nom</label>
                <input type="text" id="nom" placeholder="Votre nom">
            </div>
            
            <div class="form-group">
                <label for="prenom">Prénom</label>
                <input type="text" id="prenom" placeholder="Votre prénom">
            </div>
            
            <button type="submit">🔍 Consulter mes résultats</button>
        </form>
        
        <div class="admin-link">
            <a href="admin.html">🔧 Accéder à la page administration</a>
        </div>
        
        <div id="errorMessage" class="error">Aucun résultat trouvé. Vérifiez vos informations.</div>
        
        <div id="resultContainer" class="result-container">
            <h2 class="result-title">📊 Vos Résultats</h2>
            <div class="result-item">
                <span class="result-label">Matricule:</span>
                <span class="result-value" id="resultMatricule"></span>
            </div>
            <div class="result-item">
                <span class="result-label">Nom complet:</span>
                <span class="result-value" id="resultName"></span>
            </div>
            <div class="result-item">
                <span class="result-label">Date de naissance:</span>
                <span class="result-value" id="resultNaissance"></span>
            </div>
            <div class="result-item">
                <span class="result-label">Filière:</span>
                <span class="result-value" id="resultFiliere"></span>
            </div>
            <div class="result-item">
                <span class="result-label">Niveau:</span>
                <span class="result-value" id="resultNiveau"></span>
            </div>
            <div class="result-item">
                <span class="result-label">Moyenne:</span>
                <span class="result-value" id="resultMoyenne"></span>
            </div>
            <div class="result-item">
                <span class="result-label">Statut:</span>
                <span class="result-value" id="resultStatut"></span>
            </div>
            <div class="result-item">
                <span class="result-label">Résultat:</span>
                <span class="result-value" id="resultResultat"></span>
            </div>
        </div>
        
        <div class="footer">
            &copy; 2023 - Plateforme de Consultation des Résultats
        </div>
    </div>

    <script>
        function checkAvailableData() {
            const urlParams = new URLSearchParams(window.location.search);
            const dataId = urlParams.get('data');
            
            if (dataId && localStorage.getItem(dataId)) {
                return JSON.parse(localStorage.getItem(dataId));
            }
            
            let latestData = null;
            let latestTimestamp = 0;
            
            for (let i = 0; i < localStorage.length; i++) {
                const key = localStorage.key(i);
                if (key.startsWith('results_')) {
                    try {
                        const data = JSON.parse(localStorage.getItem(key));
                        if (data.timestamp && new Date(data.timestamp) > new Date(latestTimestamp)) {
                            latestData = data;
                            latestTimestamp = data.timestamp;
                        }
                    } catch (e) {
                        console.error('Error parsing data:', e);
                    }
                }
            }
            
            return latestData;
        }
        
        document.addEventListener('DOMContentLoaded', function() {
            const availableData = checkAvailableData();
            
            if (!availableData) {
                document.getElementById('dataMissing').style.display = 'block';
            } else {
                document.getElementById('dataMissing').style.display = 'none';
                document.getElementById('resultForm').style.display = 'block';
            }
        });
        
        document.getElementById('resultForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const availableData = checkAvailableData();
            if (!availableData) {
                document.getElementById('errorMessage').textContent = 'Aucun résultat disponible pour le moment.';
                document.getElementById('errorMessage').style.display = 'block';
                return;
            }
            
            const matricule = document.getElementById('matricule').value.trim().toUpperCase();
            const nom = document.getElementById('nom').value.trim().toUpperCase();
            const prenom = document.getElementById('prenom').value.trim().toUpperCase();
            
            if (!matricule && (!nom || !prenom)) {
                document.getElementById('errorMessage').textContent = 'Veuillez remplir soit le matricule, soit le nom et prénom.';
                document.getElementById('errorMessage').style.display = 'block';
                document.getElementById('resultContainer').style.display = 'none';
                return;
            }
            
            let student = null;
            for (let i = 0; i < availableData.data.length; i++) {
                const s = availableData.data[i];
                const sMatricule = s.matricule ? s.matricule.toString().toUpperCase() : '';
                const sNom = s.nom ? s.nom.toString().toUpperCase() : '';
                const sPrenom = s.prenom ? s.prenom.toString().toUpperCase() : '';
                
                if ((matricule && sMatricule === matricule) || 
                    (nom && prenom && sNom === nom && sPrenom === prenom)) {
                    student = s;
                    break;
                }
            }
            
            if (student) {
                document.getElementById('resultMatricule').textContent = student.matricule || 'Non renseigné';
                document.getElementById('resultName').textContent = (student.prenom || '') + ' ' + (student.nom || '');
                document.getElementById('resultNaissance').textContent = student.naissance || 'Non renseigné';
                document.getElementById('resultFiliere').textContent = student.filiere || 'Non renseigné';
                document.getElementById('resultNiveau').textContent = student.niveau || 'Non renseigné';
                document.getElementById('resultMoyenne').textContent = student.moyenne || 'Non renseigné';
                document.getElementById('resultStatut').textContent = student.statut || 'Non renseigné';
                document.getElementById('resultResultat').textContent = student.resultat || 'Non renseigné';
                
                const resultat = student.resultat ? student.resultat.toString().toLowerCase() : '';
                const statutElement = document.getElementById('resultStatut');
                const resultatElement = document.getElementById('resultResultat');
                
                if (resultat.includes('admis')) {
                    statutElement.className = "result-value success";
                    resultatElement.className = "result-value success";
                } else if (resultat.includes('échec') || resultat.includes('échoué')) {
                    statutElement.className = "result-value error";
                    resultatElement.className = "result-value error";
                } else {
                    statutElement.className = "result-value warning";
                    resultatElement.className = "result-value warning";
                }
                
                document.getElementById('resultContainer').style.display = 'block';
                document.getElementById('errorMessage').style.display = 'none';
            } else {
                document.getElementById('resultContainer').style.display = 'none';
                document.getElementById('errorMessage').style.display = 'block';
            }
        });
    </script>
</body>
</html>