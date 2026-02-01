<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Carte des Agences Bancaires - Lille</title>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Inter:wght@400;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        h1 {
            font-family: 'Playfair Display', serif;
            color: white;
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .subtitle {
            text-align: center;
            color: rgba(255,255,255,0.9);
            margin-bottom: 30px;
            font-size: 1.1rem;
        }

        #map {
            height: 600px;
            border-radius: 15px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.3);
            border: 5px solid white;
        }

        .legend {
            background: white;
            padding: 20px;
            border-radius: 15px;
            margin-top: 20px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
        }

        .legend h3 {
            margin-bottom: 15px;
            color: #333;
        }

        .legend-item {
            display: inline-block;
            margin-right: 20px;
            margin-bottom: 10px;
        }

        .legend-color {
            display: inline-block;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            margin-right: 8px;
            vertical-align: middle;
            border: 2px solid white;
            box-shadow: 0 2px 4px rgba(0,0,0,0.2);
        }

        .leaflet-popup-content-wrapper {
            border-radius: 10px;
            padding: 0;
        }

        .popup-header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 15px;
            border-radius: 10px 10px 0 0;
        }

        .popup-body {
            padding: 15px;
        }

        .popup-bank {
            font-size: 0.8rem;
            opacity: 0.9;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .popup-address {
            font-size: 1.1rem;
            font-weight: 600;
            margin-top: 5px;
        }

        .popup-manager {
            margin: 10px 0;
        }

        .popup-label {
            font-size: 0.75rem;
            color: #666;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .popup-name {
            font-size: 1.1rem;
            font-weight: 600;
            color: #333;
            margin: 5px 0;
        }

        .popup-email {
            display: inline-block;
            padding: 8px 15px;
            background: #667eea;
            color: white;
            text-decoration: none;
            border-radius: 5px;
            font-size: 0.9rem;
            transition: background 0.3s;
        }

        .popup-email:hover {
            background: #764ba2;
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 1.8rem;
            }
            #map {
                height: 400px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🏦 Carte des Agences Bancaires</h1>
        <p class="subtitle">Métropole Lilloise - Cliquez sur un marqueur pour voir les détails</p>
        
        <div id="map"></div>

        <div class="legend">
            <h3>Légende</h3>
            <div class="legend-item">
                <span class="legend-color" style="background: #e74c3c;"></span>
                <span>CIC</span>
            </div>
            <div class="legend-item">
                <span class="legend-color" style="background: #e84393;"></span>
                <span>Société Générale</span>
            </div>
            <div class="legend-item">
                <span class="legend-color" style="background: #0984e3;"></span>
                <span>Crédit Mutuel</span>
            </div>
            <div class="legend-item">
                <span class="legend-color" style="background: #00b894;"></span>
                <span>Caisse d'Épargne</span>
            </div>
        </div>
    </div>

    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <script>
        // Données des agences
        const agencies = [
            {bank:"CIC",address:"245 RUE DU GENERAL DE GAULLE",city:"LA MADELEINE",postal:"59110",manager:"Ingrid Fréchon",email:"ingrid.frechon@cic.fr",lat:50.6531,lng:3.0739},
            {bank:"CIC",address:"252 AVENUE CHARLES DE GAULLE",city:"HEM",postal:"59510",manager:"Ludovic Tournel",email:"ludovic.tournel@cic.fr",lat:50.6567,lng:3.1889},
            {bank:"CIC",address:"734 AVENUE JEAN JAURES",city:"RONCHIN",postal:"59790",manager:"Guillaume Vanduynslager",email:"guillaume.vanduynslager@cic.fr",lat:50.6042,lng:3.0894},
            {bank:"CIC",address:"263 RUE ROGER SALENGRO",city:"LEZENNES",postal:"59260",manager:"Benoit Fardel",email:"benoit.fardel@cic.fr",lat:50.6200,lng:3.1153},
            {bank:"CIC",address:"10 AVENUE DU PEUPLE BELGE",city:"LILLE",postal:"59800",manager:"Eric Cichocki",email:"eric.cichocki@cic.fr",lat:50.6375,lng:3.0647},
            {bank:"CIC",address:"71 BOULEVARD DE LA LIBERTE",city:"LILLE",postal:"59800",manager:"David Desmullier",email:"david.desmullier@cic.fr",lat:50.6267,lng:3.0700},
            {bank:"CIC",address:"31 RUE LEON GAMBETTA",city:"LILLE",postal:"59000",manager:"Laurent Courouble",email:"laurent.courouble@cic.fr",lat:50.6292,lng:3.0703},
            {bank:"CIC",address:"38 RUE DU FAUBOURG DE ROUBAIX",city:"LILLE",postal:"59800",manager:"Simon Desmazières",email:"simon.desmazieres@cic.fr",lat:50.6325,lng:3.0725},
            {bank:"CIC",address:"410 AVENUE DE DUNKERQUE",city:"LAMBERSART",postal:"59130",manager:"Gautier Lefebvre",email:"gautier.lefebvre@cic.fr",lat:50.6506,lng:3.0275},
            {bank:"CIC",address:"185 AVENUE DE LA REPUBLIQUE",city:"LA MADELEINE",postal:"59110",manager:"Sébastien Meurin",email:"sebastien.meurin@cic.fr",lat:50.6500,lng:3.0728},
            {bank:"CIC",address:"19 PLACE DU GENERAL DE GAULLE",city:"MARCQ-EN-BAROEUL",postal:"59700",manager:"Pierre-Alain Motte",email:"pierre-alain.motte@cic.fr",lat:50.6694,lng:3.0908},
            {bank:"CIC",address:"73 RUE DU GENERAL LECLERC",city:"SAINT-ANDRE-LEZ-LILLE",postal:"59350",manager:"Jean-Baptiste Vandaele",email:"jean-baptiste.vandaele@cic.fr",lat:50.6603,lng:3.0486},
            {bank:"CIC",address:"8 PLACE DE L'ABBE BONPAIN",city:"BONDUES",postal:"59910",manager:"Amaury de Saint-Aubrun",email:"amaury.desaint-aubrun@cic.fr",lat:50.7067,lng:3.1008},
            {bank:"CIC",address:"PLACE SALVADOR ALLENDE",city:"VILLENEUVE-D'ASCQ",postal:"59650",manager:"Nicolas Vanvincq",email:"nicolas.vanvincq@cic.fr",lat:50.6219,lng:3.1433},
            {bank:"CIC",address:"2 AVENUE DE LA MARQUE",city:"WASQUEHAL",postal:"59290",manager:"Grégory Leduc",email:"gregory.leduc@cic.fr",lat:50.6772,lng:3.1319},
            {bank:"CIC",address:"160 RUE DU MARECHAL FOCH",city:"LOOS",postal:"59120",manager:"Alexandre Deprez",email:"alexandre.deprez@cic.fr",lat:50.6122,lng:3.0147},
            {bank:"CIC",address:"140 RUE JEAN JAURES",city:"RONCHIN",postal:"59790",manager:"Jérôme Vandewalle",email:"jerome.vandewalle@cic.fr",lat:50.6050,lng:3.0890},
            {bank:"Société Générale",address:"42 RUE ROYALE",city:"LILLE",postal:"59800",manager:"Virginie Decruyenaere",email:"virginie.decruyenaere@socgen.com",lat:50.6378,lng:3.0619},
            {bank:"Société Générale",address:"18 PLACE DU GENERAL DE GAULLE",city:"LILLE",postal:"59800",manager:"Arnaud de Saint-Steban",email:"arnaud.desaint-steban@socgen.com",lat:50.6367,lng:3.0636},
            {bank:"Société Générale",address:"81 RUE NATIONALE",city:"LILLE",postal:"59800",manager:"Isabelle Vantorre",email:"isabelle.vantorre@socgen.com",lat:50.6350,lng:3.0628},
            {bank:"Société Générale",address:"158 RUE LEON GAMBETTA",city:"LILLE",postal:"59000",manager:"Sébastien Lepage",email:"sebastien.lepage@socgen.com",lat:50.6278,lng:3.0708},
            {bank:"Société Générale",address:"2 AVENUE DE LA MARQUE",city:"WASQUEHAL",postal:"59290",manager:"Philippe Meillassoux",email:"philippe.meillassoux@socgen.com",lat:50.6773,lng:3.1320},
            {bank:"Société Générale",address:"6 AVENUE DE LA CREATIVITE",city:"VILLENEUVE-D'ASCQ",postal:"59650",manager:"Carine Hostein",email:"carine.hostein@socgen.com",lat:50.6228,lng:3.1456},
            {bank:"Société Générale",address:"132 AVENUE DE LA REPUBLIQUE",city:"LA MADELEINE",postal:"59110",manager:"Anne-Sophie Lheureux",email:"anne-sophie.lheureux@socgen.com",lat:50.6514,lng:3.0722},
            {bank:"Société Générale",address:"19 PLACE CHARLES DE GAULLE",city:"MARCQ-EN-BAROEUL",postal:"59700",manager:"Frédéric Mortier",email:"frederic.mortier@socgen.com",lat:50.6695,lng:3.0909},
            {bank:"Crédit Mutuel",address:"10-12 RUE DE LA BASSEE",city:"LILLE",postal:"59000",manager:"Jérôme Vandaele",email:"jerome.vandaele@creditmutuel.fr",lat:50.6317,lng:3.0567},
            {bank:"Crédit Mutuel",address:"17 PLACE DE LA SOLIDARITE",city:"LILLE",postal:"59000",manager:"Grégory Desvignes",email:"gregory.desvignes@creditmutuel.fr",lat:50.6306,lng:3.0583},
            {bank:"Crédit Mutuel",address:"425 AVENUE DE DUNKERQUE",city:"LAMBERSART",postal:"59130",manager:"François-Xavier Dourlens",email:"francois-xavier.dourlens@creditmutuel.fr",lat:50.6511,lng:3.0278},
            {bank:"Crédit Mutuel",address:"18 PLACE DE LA VICTOIRE",city:"TOURCOING",postal:"59200",manager:"Pierre-Antoine Vanduynslager",email:"pierre-antoine.vanduynslager@creditmutuel.fr",lat:50.7236,lng:3.1608},
            {bank:"Crédit Mutuel",address:"160 RUE NATIONALE",city:"LILLE",postal:"59800",manager:"Ségolène de Saint-Aubert",email:"segolene.desaint-aubert@creditmutuel.fr",lat:50.6339,lng:3.0650},
            {bank:"Caisse d'Épargne",address:"7 PLACE RICHEBE",city:"LILLE",postal:"59800",manager:"Jean-Philippe Moret",email:"jean-philippe.moret@hdf.caisse-epargne.fr",lat:50.6361,lng:3.0606},
            {bank:"Caisse d'Épargne",address:"137 RUE LEON GAMBETTA",city:"LILLE",postal:"59000",manager:"Xavier Leduc",email:"xavier.leduc@hdf.caisse-epargne.fr",lat:50.6283,lng:3.0706},
            {bank:"Caisse d'Épargne",address:"20 RUE DE L'EGLISE",city:"VILLENEUVE-D'ASCQ",postal:"59650",manager:"Matthieu Delepierre",email:"matthieu.delepierre@hdf.caisse-epargne.fr",lat:50.6200,lng:3.1450},
            {bank:"Caisse d'Épargne",address:"168 AVENUE DE LA REPUBLIQUE",city:"LA MADELEINE",postal:"59110",manager:"Charlotte Desmazières",email:"charlotte.desmazieres@hdf.caisse-epargne.fr",lat:50.6508,lng:3.0725},
            {bank:"Caisse d'Épargne",address:"1 RUE DU MARECHAL FOCH",city:"LOOS",postal:"59120",manager:"Élodie Vandewalle",email:"elodie.vandewalle@hdf.caisse-epargne.fr",lat:50.6119,lng:3.0142}
        ];

        const bankColors = {
            "CIC": "#e74c3c",
            "Société Générale": "#e84393",
            "Crédit Mutuel": "#0984e3",
            "Caisse d'Épargne": "#00b894"
        };

        // Initialiser la carte
        const map = L.map('map').setView([50.6292, 3.0573], 12);

        // Ajouter les tuiles OpenStreetMap
        L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
            attribution: '© OpenStreetMap',
            maxZoom: 19
        }).addTo(map);

        // Ajouter les marqueurs
        agencies.forEach(function(agency) {
            const color = bankColors[agency.bank];
            
            // Créer une icône personnalisée
            const icon = L.divIcon({
                html: '<div style="background:' + color + ';width:24px;height:24px;border-radius:50%;border:3px solid white;box-shadow:0 2px 8px rgba(0,0,0,0.3);"></div>',
                iconSize: [24, 24],
                className: ''
            });

            // Créer le contenu du popup
            const popupContent = '<div class="popup-header">' +
                '<div class="popup-bank">' + agency.bank + '</div>' +
                '<div class="popup-address">' + agency.address + '<br>' + agency.postal + ' ' + agency.city + '</div>' +
                '</div>' +
                '<div class="popup-body">' +
                '<div class="popup-manager">' +
                '<div class="popup-label">Directeur(trice)</div>' +
                '<div class="popup-name">' + agency.manager + '</div>' +
                '</div>' +
                '<a href="mailto:' + agency.email + '" class="popup-email">📧 ' + agency.email + '</a>' +
                '</div>';

            // Créer et ajouter le marqueur
            L.marker([agency.lat, agency.lng], {icon: icon})
                .bindPopup(popupContent)
                .addTo(map);
        });

        console.log('Carte chargée avec ' + agencies.length + ' agences');
    </script>
</body>
</html>
