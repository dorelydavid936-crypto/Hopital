# Hopital
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulaire d'admission - Hôpital</title>
    <style>
        /* --- Styles pour la lisibilité et l'accessibilité --- */
        * {
            box-sizing: border-box;
        }

        body {
            font-family: Arial, Helvetica, sans-serif;
            background-color: #f4f7fc;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            background-color: #ffffff;
            max-width: 850px;
            width: 100%;
            padding: 30px 35px;
            border-radius: 12px;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
            border: 1px solid #d0dbe8;
        }

        h1 {
            color: #004080;
            font-size: 28px;
            text-align: center;
            margin-top: 0;
            border-bottom: 3px solid #004080;
            padding-bottom: 15px;
        }

        .sous-titre {
            text-align: center;
            color: #555;
            font-size: 15px;
            margin-top: -5px;
            margin-bottom: 30px;
        }

        fieldset {
            border: 2px solid #c0d0e0;
            border-radius: 8px;
            padding: 20px 25px;
            margin-bottom: 25px;
            background-color: #fafcff;
        }

        legend {
            font-size: 18px;
            font-weight: bold;
            color: #004080;
            padding: 0 12px;
            background-color: #fafcff;
            border: 1px solid #c0d0e0;
            border-radius: 20px;
            padding: 5px 15px;
        }

        .champ-groupe {
            display: flex;
            flex-direction: column;
            margin-bottom: 18px;
        }

        .champ-groupe label {
            font-weight: 600;
            font-size: 15px;
            margin-bottom: 5px;
            color: #1a2b3c;
        }

        .champ-groupe .obligatoire {
            color: #d32f2f;
            font-weight: bold;
            margin-left: 3px;
        }

        .champ-groupe input,
        .champ-groupe select,
        .champ-groupe textarea {
            padding: 12px 14px;
            font-size: 16px;
            font-family: Arial, sans-serif;
            border: 1.5px solid #b0c4de;
            border-radius: 6px;
            background-color: #ffffff;
            transition: border 0.2s;
        }

        .champ-groupe input:focus,
        .champ-groupe select:focus,
        .champ-groupe textarea:focus {
            border-color: #004080;
            outline: 2px solid #b3d4fc;
            box-shadow: 0 0 0 2px rgba(0, 64, 128, 0.2);
        }

        .champ-groupe textarea {
            resize: vertical;
            min-height: 70px;
        }

        /* Disposition en ligne pour certains champs */
        .ligne-deux {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .ligne-trois {
            display: grid;
            grid-template-columns: 1fr 1fr 1fr;
            gap: 20px;
        }

        /* Groupe des cases à cocher (consentements) */
        .groupe-checkbox {
            display: flex;
            align-items: flex-start;
            gap: 12px;
            margin-bottom: 15px;
            background-color: #f0f5fa;
            padding: 15px;
            border-radius: 6px;
            border-left: 4px solid #004080;
        }

        .groupe-checkbox input[type="checkbox"] {
            width: 20px;
            height: 20px;
            margin-top: 2px;
            flex-shrink: 0;
            accent-color: #004080;
            cursor: pointer;
        }

        .groupe-checkbox label {
            font-size: 15px;
            line-height: 1.5;
            color: #1a2b3c;
            cursor: pointer;
        }

        .groupe-checkbox label strong {
            color: #004080;
        }

        /* Bouton de soumission */
        .bouton-submit {
            background-color: #004080;
            color: white;
            font-size: 20px;
            font-weight: bold;
            padding: 16px 30px;
            border: none;
            border-radius: 40px;
            width: 100%;
            cursor: pointer;
            transition: background-color 0.2s, transform 0.1s;
            letter-spacing: 1px;
            margin-top: 10px;
        }

        .bouton-submit:hover {
            background-color: #002b55;
        }

        .bouton-submit:active {
            transform: scale(0.99);
        }

        /* Mention légale */
        .mentions {
            font-size: 13px;
            color: #555;
            text-align: center;
            margin-top: 15px;
            border-top: 1px solid #d0dbe8;
            padding-top: 15px;
        }

        /* Responsive */
        @media (max-width: 700px) {
            .container {
                padding: 20px;
            }
            .ligne-deux,
            .ligne-trois {
                grid-template-columns: 1fr;
                gap: 0;
            }
            legend {
                font-size: 16px;
            }
            h1 {
                font-size: 22px;
            }
        }

        /* Style pour l'impression */
        @media print {
            body {
                background-color: white;
                padding: 10px;
            }
            .container {
                box-shadow: none;
                border: 1px solid #aaa;
            }
            .bouton-submit {
                display: none;
            }
            .champ-groupe input,
            .champ-groupe textarea {
                border: 1px solid #000;
            }
        }
    </style>
</head>
<body>

    <div class="container">
        <h1> Formulaire d'admission</h1>
        <p class="sous-titre">a remplir par le patient </p>

        <form action="traiter.php" method="POST">
           
            <fieldset>
                <legend> Identite & contact</legend>

                <div class="ligne-deux">
                    <div class="champ-groupe">
                        <label for="nom">Nom </label>
                        <input type="text" id="nom" name="nom" placeholder="Entrer votre nom" required aria-required="true">
                    </div>
                    <div class="champ-groupe">
                        <label for="prenom">Prenom </label>
                        <input type="text" id="prenom" name="prenom" placeholder="Entrer votre prenom" required>
                    </div>
                </div>

                <div class="ligne-trois">
                    <div class="champ-groupe">
                        <label for="date_naissance">Date de naissance <span class="obligatoire">*</span></label>
                        <input type="date" id="date_naissance" name="date_naissance" required>
                    </div>
                    <div class="champ-groupe">
                        <label>Sexe</label>
                        <div style="display:flex; gap:20px; padding-top:8px;">
                            <label><input type="radio" name="sexe" value="M" checked> Masculin</label>
                            <label><input type="radio" name="sexe" value="F"> Feminin</label>
                        </div>
                    </div>
                   
                </div>

                <div class="champ-groupe">
                    <label for="adresse">Adresse complete <span class="obligatoire">*</span></label>
                    <input type="text" id="adresse" name="adresse" placeholder="65 Delmas, Haiti" required>
                </div>

                <div class="ligne-deux">
                    <div class="champ-groupe">
                        <label for="telephone">Telephone <span class="obligatoire">*</span></label>
                        <input type="tel" id="telephone" name="telephone" placeholder="+509 xxxx-xxxx" required>
                    </div>
                    <div class="champ-groupe">
                        <label for="email">Email</label>
                        <input type="email" id="email" name="email" placeholder="smartlab@email.com">
                    </div>
                </div>
                <div class="bouton-submit">
                        <button type="submit" class="bouton-submit"> Envoyer</button>
                    </div>
            </fieldset>
            
</body>
</html>
