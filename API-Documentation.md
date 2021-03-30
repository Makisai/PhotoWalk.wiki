# Route Overview
* [Authentifizierung](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#authentifizierung)
  * [Registrierung](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#registrierung)
  * [Login](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#login)
  * [Logout](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#logout)
* [Startseite](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#startseite)
  * [Letzer Photowalk](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#letzter-photowalk)
  * [Alle Photos zum Photowalk](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#alle-photos-zum-photowalk)
* [Photowalk Overview](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photowalk-overview)
  * [Alle Photowalks](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#alle-photowalks)
  * [Bearbeitete Photowalks](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#bearbeitete-photowalks) 
* [Photowalk Detail](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photowalk-detail)
  * [Photowalk Detail lesen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photowalk-details-lesen)
  * [Photo hochladen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photo-hochladen)
  * [Photo liken](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photo-liken)
  * [Like löschen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#like-löschen)
* [My Photos](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#my-photos)
  * [Alle Photos zum User](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#alle-photos-zum-user)
  * [Alle Photos aller Freunde zum User](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#alle-photos-aller-freunde-zum-user)
* [My Friends](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#my-friends)
  * [Alle Freundschaften zum User](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#alle-freundschaften-zum-user)
  * [User mit Username finden](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#user-mit-username-finden)
  * [Freundschaft hinzufügen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#freundschaft-hinzufügen)
  * [Freundschaft akzeptieren](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#freundschaft-akzeptieren)
  * [Freundschaft löschen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#freundschaft-löschen)
* [Einstellung](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#einstellungen)
  * [Username ändern](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#username-ändern)
  * [Profilbild ändern](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#profilbild-ändern)
  * [Password ändern](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#password-ändern)
  * [User löschen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#user-löschen)
  * [Alle Photos vom User löschen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#alle-photos-vom-user-löschen)


# Authentifizierung

##   Registrierung  

> **Sample Call** :

 ```javascript
POST {url}/api/users/register

{
     "username":"michelle99",
     "email":"michelle99@email.de",
     "password":"supergeheim"
}
  ```
 
> **Success Code** : `201`

> **Success Response** : 
 ```javascript
    {message: "User erfolgreich registriert"}
  ```

> **Error Code:** : `400`

> **Error Response** : 
 ```javascript
    {message: "Username is already used"}
 ```
> **Error Code:** : `409`

> **Error Response** : 
 ```javascript
    {message: "Email is already used"}
 ```
> **Error Code:** : `500`

> **Error Response** : 
 ```javascript
    {message: "Please fill out all fields"}
 ```

##   Login

> **Sample Call** :

 ```javascript
POST {url}/api/users/login

{
     "email":"michelle99@email.de",
     "password":"supergeheim"
}
  ```
 
> **Success Code** : `200`

> **Success Response** : 

 ```javascript
{
     "username":"michelle99",
     "email":"michelle99@email.de",
     "profilePicture": "/profilePics/defaultProfile.png",
     "token": "xxxx-xxxxx-xxxxx-xxxxx-xxxxxxxx"
}
  ```
 
> **Error Code:** : `401`

> **Error Response** : 
 ```javascript
    {message: "password or email incorrect"}
 ```

##   Logout

> **Sample Call** :

 ```javascript
POST {url}/api/users/logout
  ```
 
> **Success Code** : `200`

> **Success Response** : 
 ```javascript
    {message: "you're logged out"}
 ```
# Startseite

## Letzter Photowalk

> **Sample Call** :

 ```javascript
GET {url}/api/photowalks/last
  ```
 
> **Success Code** : `200`

> **Success Response** : 
 ```javascript
    {
       "id": 1,
       "name": "Kreise ziehen im Park",
       "length": 180,
       "region": "Hamburger Stadtpark",
       "description": "Dieser PhotoWalk führt Dich einmal durch das grüne Herz von Hamburg. Der 1914 eröffnete Park ist für viele in Hamburg Lebende der beste Ort zum gemeinsamen Grillen oder ideal für einen Sonntagsspaziergang. Dieser PhotoWalk führt Dich an einigen der 23 Kunstwerke vorbei, die im Park zu finden sind. Kannst Du mit Hilfe der Statuen die Photochallenges bewältigen? Neben den Statuen wird Dir auf diesem Spaziergang auch eins von Hamburgs bekanntesten Gebäuden begegnen: Der 1930 zum Planetarium umgebaute Wasserturm. Dieser PhotoWalk beginnt und endet in sehr kurzer Laufreichweite zur Hamburger U-Bahn. Wir empfehlen aus Richtung der U-Bahn Saarlandstraße zu beginnen und den Spaziergang nahe der U-Bahn Borgweg abzuschließen."
    }
  ```


> **Error Code:** : `404`

> **Error Response** : 

 ```javascript
{
    "No edited photowalks"
}
  ```
> **Error Code:** : `401`

> **Error Response** : 
 ```javascript
    {message: "Unauthorized"}
  ```


## Alle Photos zum Photowalk

> **Sample Call** :

 ```javascript
//GET {url}/api/photos/photowalk/:PhotowalkId
GET {url}/api/photos/photowalk/1
  ```
 
> **Success Code** : `200`

> **Success Response** : 
 ```javascript
    [
        {
            "id": 2,
            "photo_link": "app\\uploads\\1610808831721wallpaper.jpg",
            "challengeId": 1,
            "userId": 1,
            "likeCount": "0"
        }
    ]
  ```
> **Error Code:** : `500`

> **Error Response** : 
 ```javascript
    {message: "Fehler beim Auslesen der Photos zum Photowalk mit id = 1"}
 ```
> **Error Code:** : `401`

> **Error Response** : 
 ```javascript
    {message: "Unauthorized"}
 ```


# Photowalk Overview

## Alle Photowalks

> **Sample Call** :

 ```javascript
    GET {url}/api/photowalks
  ```
 
> **Success Code** : `200`

> **Success Response** : 

 ```javascript
    [
      "photowalks": [
        {
            "id": 1,
            "name": "Photowalk 1",
            "length": 2.7,
            "region": "Wandsbek",
            "route": "Link zur Route"
        },
        {
            "id": 2,
            "name": "Photowalk 2",
            "length": 3.5,
            "region": "Hamburg Mitte",
            "route": "Link zur Route 2"
        },
        {
            "id": 3,
            "name": "Photowalk 3",
            "length": 5,
            "region": "Hafencity",
            "route": "Link zur Route 3"
        }
      ],
      "editedPhotowalks"[
          1
      ]
    ]
```

> **Error Code:** : `401`

> **Error Response** : 

 ```javascript
    {message: "Unauthorized"}
 ```
 
 
 
# Photowalk Detail

## Photowalk Details lesen

> **Sample Call** :

 ```javascript
//GET {url}/api/photowalks/:PhotowalkId
GET {url}/api/photowalks/2
  ```
 
> **Success Code** : `200`

> **Success Response** : 

 ```javascript
    {
		"id": 2,
		"name": "Bei Wind und Wellen",
		"length": 90,
		"region": "Hafencity",
		"description": "Die Hafencity ist Hamburgs neuester Stadtteil, trägt aber auch sehr viel Tradition und Geschichte mit sich. Auf diesem Walk kannst Du viele der Facetten erleben, die Hamburg unserer Meinung nach zu der schönsten Stadt im Norden machen: Die Nähe zum Wasser, der frische Wind, der einem auch bei Hamburger Schietwetter erfrischend um die Nase weht, das UNESCO-Welterbe die Speicherstadt und innovative, moderne Architektur mit viel Glas.Lass Dich von diesem PhotoWalk von den Elbbrücken zur Elbphilharmonie führen. Versuche doch mal einmal im Monat auf diesen Walk zu gehen und lasse Dich von der Entwicklung und Veränderung dieses Stadtteils überraschen. Vielleicht kannst Du ja mit Deinen Fotos die Entwicklung einer neuen Konstruktion festhalten. ",
		"challenges": [
			{
				"id": 11,
				"description": "Klarer Durchblick",
				"lat": 53.53521336640151,
				"lng": 10.024162351676146,
				"photowalkId": 2
			},
			{
				"id": 12,
				"description": "Herausragend",
				"lat": 53.53684950227621,
				"lng": 10.017179843560202,
				"photowalkId": 2
			},
			...
		],
		"waypoints": [
			{
				"id": 61,
				"lat": 53.53521336640151,
				"lng": 10.024162351676146,
				"photowalkId": 2
			},
			{
				"id": 62,
				"lat": 53.53538689692047,
				"lng": 10.023538075184806,
				"photowalkId": 2
			},
			{
				"id": 63,
				"lat": 53.535104055808205,
				"lng": 10.023295920352979,
				"photowalkId": 2
			},
			...
		]
	}
```
 
> **Error Code:** : `500`

> **Error Response** : 
 ```javascript
    {message: "Fehler beim Auslesen des Photowalks mit id = 2"}
 ```
> **Error Code:** : `401`

> **Error Response** : 
 ```javascript
    {message: "Unauthorized"}
 ```

## Photo hochladen

> **Sample Call** :

 ```javascript
POST {url}/api/photos

	{
		"photo_link": "examplefile.png",
		"challengeId": "1"
	}
  ```
 
> **Success Code** : `201`

> **Success Response** : 
 ```javascript
    {message: "Photo erfolgreich hochgeladen"}
 ```
> **Error Code:** : `400`

> **Error Response** : 
 ```javascript
    {message: "content cannot be empty!"}
 ```
> **Error Code:** : `500`

> **Error Response** : 
 ```javascript
    {message: "Some error occurred while creating the Photo"}
 ```


## Photo liken

> **Sample Call** :

 ```javascript
//POST {url}/api/likes/:photoId
POST {url}/api/likes/2
  ```
 
> **Success Code** : `200`

> **Success Response** : 
 ```javascript
    {message: "Photo erfolgreich geliked!"}
 ```
> **Error Code:** : `401`

> **Error Response** : 
 ```javascript
    {message: "Unauthorized"}
 ```
## Like löschen

> **Sample Call** :

 ```javascript
//DELETE {url}/api/likes/:photoId
DELETE {url}/api/likes/2
  ```
 
> **Success Code** : `200`

> **Success Response** : 
 ```javascript
    {message: "Like erfolgreich gelöscht!"}
 ```
> **Error Code:** : `401`

> **Error Response** : 
 ```javascript
    {message: "Unauthorized"}
 ```
 
 
# My Photos

## Alle Photos zum User

> **Sample Call** :

 ```javascript
GET{url}/api/photos/user
  ```
 
> **Success Code** : `200`

> **Success Response** : 
 ```javascript
    [
        {
            "id": 2,
            "photo_link": "app\\uploads\\1610808831721acb.jpg",
            "challengeId": 13,
            "userId": 1,
            "likeCount": "2",
	    "liked": 1,
	    "challenge": {
		"description": "Spiegel",
		"photowalkId": 2
	    }
        },
        {
            "id": 5,
            "photo_link": "app\\uploads\\1610880480730def.JPG",
            "challengeId": 3,
            "userId": 1,
            "likeCount": "0",
	    "liked": null,
	    "challenge": {
		"description": "Lächeln und gemeinsam winken",
		"photowalkId": 1
	    }
        }
    ]
 ```
 
> **Error Code:** : `500`

> **Error Response** : 
 ```javascript
    {message: "Fehler beim Auslesen der Photos des Users"}
 ```
> **Error Code:** : `401`

> **Error Response** : 
 ```javascript
    {message: "Unauthorized"}
 ```
 
 
 ## Alle Photos aller Freunde zum User
 
 > **Sample Call** :

 ```javascript
GET{url}/api/photos/friends
  ```
 
> **Success Code** : `200`

> **Success Response** : 
 ```javascript
    [
        {
            "id": 4,
            "photo_link": "/uploads/thumbnail1616497988115flower.png",
            "challengeId": 22,
            "userId": 3,
            "likeCount": "1",
            "liked": null,
            "challenge": {
                "description": "Die grüne Stadt",
                "photowalkId": 3
            },
            "user": {
                "username": "mitch"
            }
        }
    ]
 ```
 
> **Error Code:** : `500`

> **Error Response** : 
 ```javascript
    {message: "Fehler beim Auslesen der Photos des Users"}
 ```
> **Error Code:** : `401`

> **Error Response** : 
 ```javascript
    {message: "Unauthorized"}
 ```
 
# My Friends

## Alle Freundschaften zum User

> **Sample Call** :

 ```javascript
GET {url}/api/users/friends
  ```
 
> **Success Code** : `200`

> **Success Response** : 

 ```javascript
    {
        "friends": [
            {
                "id": 3,
                "username": "mitch",
                "profile_picture": "/profilePics/defaultProfile.png",
                "friendship": {
                    "accepted": true,
                    "first_move": true
                }
            }
        ]
    }
```

> **Error Code:** : `401`

> **Error Response** : 
 ```javascript
    {message: "Unauthorized"}
 ```
 
 
## User mit Username finden

> **Sample Call** :

 ```javascript
//GET {url}/api/users/search/:username
GET {url}/api/users/search/mi
  ```
 
> **Success Code** : `200`

> **Success Response** : 

 ```javascript
    {
        "id": 8,
        "username": "mi",
        "profile_picture": "/profilePics/defaultProfile.png"
    }
  ```
  
> **Error Code:** : `401`

> **Error Response** : 
 ```javascript
    {message: "Unauthorized"}
 ```
 
 
## Freundschaft hinzufügen

> **Sample Call** :

 ```javascript
//POST {url}/api/friendships/:friendId
POST {url}/api/friendships/1
  ```
 
> **Success Code** : `201`

> **Success Response** : 
 ```javascript
    {
        "message": "Freundschaft erfolgreich erstellt"
    }
 ```
> **Error Code:** : `400`

> **Error Response** : 
 ```javascript
    {
        message: "Freundschaft existiert bereits!"
    }
 ```
 
  ```javascript
    {
        "message": "Ids müssen unterschiedlich sein!"
    }
 ```
 
  ```javascript
    {
        "message": "Content can not be empty!"
    }
 ```
 
> **Error Code:** : `401`

> **Error Response** : 
 ```javascript
    {message: "Unauthorized"}
 ```
## Freundschaft akzeptieren

> **Sample Call** :

 ```javascript
//PUT {url}/api/friendships/:friendId
PUT {url}/api/friendships/1
  ```
 
> **Success Code** : `200`

> **Success Response** : 
 ```javascript
    {
        "message": "Freundschaft erfolgreich akzeptiert."
    }
  ```
> **Error Code:** : `401`

> **Error Response** : 
 ```javascript
    {message: "Unauthorized"}
 ```

## Freundschaft löschen

> **Sample Call** :

 ```javascript
//DELETE {url}/api/friendships/:friendId
DELETE {url}/api/friendships/1
  ```
 
> **Success Code** : `200`

> **Success Response** : 
 ```javascript
    {
        "message": "Freundschaft wurde erfolgreich gelöscht!"
    }
  ```
> **Error Code:** : `401`

> **Error Response** : 
 ```javascript
    {message: "Unauthorized"}
 ```
 
 
# Einstellungen

## Username ändern

> **Sample Call** :

 ```javascript
PATCH {url}/api/users/updateUsername
{
    "newUsername":"mike97"
}
  ```
 
> **Success Code** : `200`

> **Success Response** : 
 ```javascript
    {
        message: "Username erfolgreich erneuert."
    }
  ```
> **Error Code:** : `404`

> **Error Response** : 
 ```javascript
    {message: "Kein Username gegeben!"}
 ```
> **Error Code:** : `409`

> **Error Response** : 
 ```javascript
    {message: "Username bereits vergeben."}
 ```
 > **Error Code:** : `430`

> **Error Response** : 
 ```javascript
    {message: "Username hat sich nicht geändert!"}
 ```
> **Error Code:** : `500`

> **Error Response** : 
 ```javascript
    {message: "Some error occurred while updating."}
 ```

## Profilbild ändern

> **Sample Call** :

 ```javascript
PATCH {url}/api/users/updateProfilePicture
 {
    "profile_picture": "examplefile.png"
}
  ```
 
> **Success Code** : `200`

> **Success Response** : 
 ```javascript
{
	"message": "Profilbild erfolgreich erneuert",
	"path": "/profilePics/small1617109032357IMG_3536.JPG"
}
  ```
> **Error Code:** : `400`

> **Error Response** : 
 ```javascript
    {message: "content cannot be empty!"}
 ```
> **Error Code:** : `500`

> **Error Response** : 
 ```javascript
    {message: "Some error occurred while updating the ProfilePicture"}
 ```

## Password ändern

> **Sample Call** :

 ```javascript
PUT {url}/api/users/updatePassword
{
    "oldPassword":"supergeheim",
    "newPassword":"superdupergeheim"
}
  ```
 
> **Success Code** : `200`

> **Success Response** : 
 ```javascript
    {
        message: "Password erfolgreich erneuert."
    }
  ```
> **Error Code:** : `400`

> **Error Response** : 

 ```javascript
    {"message": "Password has to have at least 8 characters"}
 ```
> **Error Code:** : `401`

> **Error Response** : 
 ```javascript
    {"message": "Current password is incorrect"}
 ```
> **Error Code:** : `500`

> **Error Response** : 

    {"message": "Some error occurred while updating."}


## User löschen

> **Sample Call** :

 ```javascript
DELETE {url}/api/users/deleteUser
  ```
 
> **Success Code** : ``

> **Success Response** : 
 ```javascript
    {
        message: "User erfolgreich gelöscht"
    }
 ```
> **Error Code:** : `500`

> **Error Response** : 
 ```javascript
    {message: "Could not delete User"}
 ```
 
 
## Alle Photos vom User löschen
> **Sample Call** :

 ```javascript
DELETE {url}/api/photos/deleteUserAllPhotos
  ```
> **Success Code** : `200`

> **Success Response** : 
 ```javascript
    {message: "Photos erfolgreich gelöscht"}
  ```
> **Error Code:** : `500`

> **Error Response** : 
 ```javascript
    {message: "Fehler beim Auslesen der Photos des Users"}
 ```