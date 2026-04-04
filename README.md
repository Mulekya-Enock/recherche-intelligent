# recherche-intelligent
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Recherche et Tri par Moyenne</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #f4f4f4; padding: 20px; text-align: center; }
        .container { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 0 10px rgba(0,0,0,0.1); max-width: 800px; margin: auto; }
        input { padding: 10px; width: 200px; border: 1px solid #ccc; border-radius: 4px; }
        button { padding: 10px 15px; cursor: pointer; background: #007bff; color: white; border: none; border-radius: 4px; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th { background: #007bff; color: white; padding: 10px; }
        td { border: 1px solid #ddd; padding: 10px; }
        #message { color: red; margin-top: 10px; font-weight: bold; }
    </style>
</head>
<body>

<div class="container">
    <h2>🔍 Recherche et Filtrage</h2>
    
    <input type="text" id="entreeUtilisateur" placeholder="Nom, Prénom ou Postnom...">
    <button onclick="rechercherEtFiltrer()">Rechercher</button>
    <button onclick="initialiser()" style="background:#6c757d;">Effacer</button>

    <div id="message"></div>

    <table>
        <thead>
            <tr>
                <th>Nom</th>
                <th>Prénom</th>
                <th>Postnom</th>
                <th>Moyenne</th>
            </tr>
        </thead>
        <tbody id="corpsTableau"></tbody>
    </table>
</div>

<script>
    // 1. NOS DONNÉES DE BASE (Listes simples)
    let noms = ["Kasereka", "kasereka", "kamabale", "Kambale", "kambale","mutola"];
    let prenoms = ["muyalo", "mukewa", "mulekya", "mwanaweka", "sivi","feruzi"];
    let postnoms = ["placide", "jeancy", "enock", "robert", "mystere","dieudonner"];
    let moyennes = [15, 18, 12, 9, 14];

    // 2. FONCTION POUR AFFICHER
    function afficher(indices) {
        let tableau = document.getElementById("corpsTableau");
        tableau.innerHTML = "";
        
        for (let i = 0; i < indices.length; i++) {
            let index = indices[i];
            tableau.innerHTML += "<tr>" +
                "<td>" + noms[index] + "</td>" +
                "<td>" + prenoms[index] + "</td>" +
                "<td>" + postnoms[index] + "</td>" +
                "<td>" + moyennes[index] + "/20</td>" +
            "</tr>";
        }
    }

    // 3. LA LOGIQUE DE RECHERCHE ET FILTRAGE
    function rechercherEtFiltrer() {
        let saisie = document.getElementById("entreeUtilisateur").value.toLowerCase();
        let message = document.getElementById("message");
        let resultatsIndices = []; // Cette liste stockera les positions (0, 1, 2...) des personnes trouvées

        message.innerHTML = ""; // On vide le message d'erreur

        // ÉTAPE A : On cherche dans les 3 listes
        for (let i = 0; i < noms.length; i++) {
            if (noms[i].toLowerCase() == saisie || 
                prenoms[i].toLowerCase() == saisie || 
                postnoms[i].toLowerCase() == saisie) {
                
                resultatsIndices.push(i); // On garde l'index de la personne trouvée
            }
        }

        // ÉTAPE B : On vérifie si on a trouvé quelque chose
        if (resultatsIndices.length == 0) {
            message.innerHTML = "Aucun résultat trouvé pour '" + saisie + "'";
            document.getElementById("corpsTableau").innerHTML = "";
        } else {
            // ÉTAPE C : On trie les résultats par la moyenne (du plus grand au plus petit)
            resultatsIndices.sort(function(a, b) {
                return moyennes[b] - moyennes[a];
            });

            // ÉTAPE D : On affiche les résultats triés
            afficher(resultatsIndices);
        }
    }

    function initialiser() {
        document.getElementById("entreeUtilisateur").value = "";
        // On affiche tout par défaut au début (trié par moyenne)
        let tous = [0, 1, 2, 3, 4];
        tous.sort((a,b) => moyennes[b] - moyennes[a]);
        afficher(tous);
    }

    initialiser(); // Lancement automatique
</script>

</body>
</html>
