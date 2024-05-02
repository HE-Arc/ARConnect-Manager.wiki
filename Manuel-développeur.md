## Routes

### Indications

- `🔒` : route restreinte d'accès à un utilisateur connecté uniquement. Nécessite de passer en paramètre dans le header le champ suivant : \
`Authorization: Token {Token_du_compte}`

- `⛔` : idem, mais restreinte exclusivement aux comptes administrateurs

- `{Tournament_ID}` : remplacer par l'ID du tournoi ciblé par la route

- `->` : réponse de la route en cas de succès

---

### Utilisateurs

- `[POST] ~/api/user/register/` \
Enregistre un nouveau utilisateur. Nécessite de passer dans le body `username`, `password1` et `password2`. \
`->` 204 NO CONTENT

- `[POST]  ~/api/user/login/` \
Connecte l'utilisateur. nécessite de passer dans le body `username` et `password`. \
`->` 200 OK + un token dans le body identifiant la session de l'utilisateur. Il est important de conserver ce token

- `🔒 [POST] ~/api/user/logout/` \
Déconnecte l'utilisateur associé au token \
`->` 200 OK + détruit le token

- `🔒 [GET] ~/api/user/` \
Retourne des informations sur l'utilisateur \
`->` 200 OK + retourne les infos sur l'utilisateur. Exemple de réponse :
```json
{
    "user_info": {
        "username": "bob", //le nom d'utilisateur
        "isAdmin": true,   //indique si l'utilisateur est un administrateur
        "tournaments": [   //tableau contenant les tournois auquel l'utilisateur est inscrit
            1,
            4
        ]
    }
}
```



### Tournois

- `[GET] /api/tournaments/{Tournament_ID}/` \
Retourne les informations d'un tournoi \
`->` 200 OK + retourne dans le body les informations du tournoi. Exemple de réponse :
```json
{
    "url": "http://127.0.0.1:8000/api/tournaments/24/",        //l'URL du tournoi
    "id": 24,                                                  //l'ID du tournoi
    "name": "Lorem",                                           //le nom du tournoi
    "description": "Lorem Ipsum...",                           //la description du tournoi
    "state": 3,                                                //l'état actuel du tournoi
    "challonge_image_url": "https://challonge.com/Lorem.svg",  //l'URL de l'image live de la feuille du tournoi
    "players": [                                               //les IDs des joueurs inscrits au tournoi
        1,
        2,
        6,
        8
    ]
}
```

- `[GET] /api/tournaments/` \
Retourne tous les tournois \
`->` 200 OK + retourne un tableau contenant les infos de tous les tournois

- `[POST] /api/tournaments/` \
Crée un nouveau tournoi. Voir ci-dessous pour les informations à passer dans le body de la requête \
`->` 201 CREATED + retourne les informations du tournoi créé
```json
{
    "name": "lorem",              //le nom du tournoi
    "description": "lorem ipsum" //la description du tournoi
}
```


### Inscription aux tournois



[POST] /api/tournamentitems -> crée un nouveau tournois
[PUT] /api/tournamentitems/[ID]/ -> update un tournois
[DELETE] /api/tournamentitems/[ID]/ -> supprime un tournois




[POST] api/tournaments/{tournamentID}/register/
Inscrit l'utilisateur à un tournoi
-> 204 NO CONTENT si OK

[POST] api/tournaments/{tournamentID}/unregister/ 
Désinscrit l'utilisateur à un tournoi
-> 204 NO CONTENT si OK

[POST] api/tournaments/{Tournament_ID}/open_registration/
Ouvre les inscriptions des utilisateurs au tournoi
Change l'état du tournoi de 0 (fermé) -> 1 (ouvert aux inscriptions)

[POST] api/tournaments/{Tournament_ID}/start/
⚠️ nécessite minimum 2 participants inscrits au tournoi
Démarre le tournoi et le crée dans Challonge (l'api de tournois)
Change l'état du tournoi de 1 (ouvert aux inscriptions) -> 2 (en cours)
À partir de maintenant, il est possible de consulter la liste des matchs du tournoi avec la route matches ci-dessous et la route pour choper des infos sur le tournoi (get tournoi de base) renvoie également l'URL de l'image live de la feuille de tournois

[POST] api/tournaments/{Tournament_ID}/matches/
⚠️ nécessite que le tournoi ait été démarré
Renvoie la liste de tous les matchs du tournoi
Structure d'un match :
{
        "id": 364056331, //id du match
        "round": 1, //round du match dans le tournoi
        "scores_csv": "1-24", //score (vide ("") si pas encore de score)
        "state": "complete", //état du match (open, pending, complete)
        "player1_id": 229951344, //id du joueur1 (null si pas encore défini, par exemple le match de finale au début du tournoi
        "player2_id": 229951345, //id du joueur2 (idem que joueur1)
        "winner_id": 229951345, //id du joueur aant gagné le match (null si pas encore de gagnant)
        "player1_name": "test2", //nom du j1
        "player2_name": "test3" //nom du j2
}
 

[POST] api/tournaments/{Tournament_ID}/scores/
⚠️ nécessite que le match soit démarré (state 2, en cours. Démarrage avec .../start/)
Met à jour le score d'un match. Le gagnant d'un match est automatiquement définit comme étant celui avec le + de points, en cas d'égalité c'est le joueur 1
BODY :
{
    "match_id": "363962268", //id du match (string)
    "player1_id": "229895714", //id du j1 (string)
    "player2_id": "229895715", //id du j2 (string)
    "score_p1": 10, //score du j1 (int, >= 0)
    "score_p2": 5 //score du j2 (int, >= 0)
}



[POST] api/tournaments/{Tournament_ID}/finish/
⚠️ nécessite que tous les scores des matchs aient été renseignés
Met fin au tournoi, le figeant ainsi dans Challonge
Change l'état du tournoi de 2 (en cours) -> 3 (terminé)
j'ai également mis à jour les résultats retournés par les 2 routes qui chopent des infos sur un ou plusieurs tournois. Voici  un exemple  :

{
    "url": "http://127.0.0.1:8000/api/tournaments/23/",
    "id": 23,
    "name": "Mon nouveau nom",
    "description": "ma nouvelle description",
    "state": 3,
    "challonge_image_url": "https://challonge.com/Monnouveaunom_622.svg",
    "players": [
        1,
        4,
        5
    ]
}