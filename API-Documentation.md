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
  * [Photo löschen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photo-löschen)
  * [Photo liken](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photo-liken)
  * [Like löschen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#like-löschen)
* [My Photos](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#my-photos)
  * [Alle Photos zum User](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#alle-photos-zum-user)
  * [Photo löschen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photo-löschen)
* [My Friends](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#my-friends)
  * [Alle Freundschaften zum User](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#alle-freundschaften-zum-user)
  * [User mit Username finden](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#user-mit-username-finden)
  * [Freundschaft hinzufügen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#freundschaft-hinzufügen)
  * [Freundschaft akzeptieren](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#freundschaft-akzeptieren)
  * [Freundschaft löschen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#freundschaft-löschen)
* [Einstellung](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#einstellungen)
  * [User Daten zum User](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#user-daten-zum-user)
  * [Username ändern](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#username-ändern)
  * [Profilbild ändern](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#profilbild-ändern)
  * [Password ändern](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#password-ändern)
  * [User löschen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#user-löschen)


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
       "name": "Photowalk 1",
       "length": 2.7,
       "region": "Wandsbek",
       "route": "Link zur Route",
       "description": "Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet."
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

    {
        "id": 2,
        "name": "Photowalk 2",
        "length": 3.5,
        "region": "Hamburg Mitte",
        "route": "Link zur Route 2",
        "description": "Duis autem vel eum iriure dolor in hendrerit in vulputate velit esse molestie consequat, vel illum dolore eu feugiat nulla facilisis at vero eros et accumsan et iusto odio dignissim qui blandit praesent luptatum zzril delenit augue duis dolore te feugait nulla facilisi. Lorem ipsum dolor sit amet,",
        "challenges": [
            {
                "id": 3,
                "description": "Challenge 3 Description",
                "photowalkId": 2
            },
            {
                "id": 4,
                "description": "Challenge 4 Description",
                "photowalkId": 2
            }
        ]
    }
 
> **Error Code:** : `500`

> **Error Response** : 

    {message: "Fehler beim Auslesen des Photowalks mit id = 1"}

> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}


## Photo hochladen

> **Sample Call** :

 ```javascript
//POST {url}/api/photos/
 {
    "photo_link": "examplefile.png",
    "challengeId": "1"
}
  ```
 
> **Success Code** : `201`

> **Success Response** : 

    {message: "Photo erfolgreich hochgeladen"}
 
> **Error Code:** : `400`

> **Error Response** : 

    {message: "content cannot be empty!"}

> **Error Code:** : `500`

> **Error Response** : 

    {message: "Some error occurred while creating the Photo"}


## Photo löschen

> **Sample Call** :

 ```javascript
//DELETE {url}/api/photos/:PhotoId
DELETE {url}/api/photos/1
  ```
 
> **Success Code** : `200`

> **Success Response** : 

    {message: "Photo erfolgreich gelöscht"}
 
> **Error Code:** : `404`

> **Error Response** : 

    {message: "Photo mit id=${id} wurde nicht gefunden!"}

> **Error Code:** : `500`

> **Error Response** : 

    {message: "Could not delete Photo with id= + id"}


## Photo liken

> **Sample Call** :

 ```javascript
//POST {url}/api/likes/:photoId
POST {url}/api/likes/2
  ```
 
> **Success Code** : `200`

> **Success Response** : 

    {message: "Photo erfolgreich geliked!"}

> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}

## Like löschen

> **Sample Call** :

 ```javascript
//DELETE {url}/api/likes/:photoId
DELETE {url}/api/likes/2
  ```
 
> **Success Code** : `200`

> **Success Response** : 

    {message: "Like erfolgreich gelöscht!"}

> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}

# My Photos

## Alle Photos zum User

> **Sample Call** :

 ```javascript
//GET{url}/api/photos/user
GET {url}/api/photos/user
  ```
 
> **Success Code** : `200`

> **Success Response** : 

    [
        {
            "id": 2,
            "photo_link": "app\\uploads\\1610808831721wallpaper.jpg",
            "challengeId": 1,
            "userId": 1,
            "likeCount": "0"
        },
        {
            "id": 5,
            "photo_link": "app\\uploads\\1610880480730Aromastoffe.JPG",
            "challengeId": 3,
            "userId": 1,
            "likeCount": "0"
        }
    ]
 
> **Error Code:** : `500`

> **Error Response** : 

    {message: "Fehler beim Auslesen der Photos des Users"}

> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}

## Photo löschen

> **Sample Call** :

 ```javascript
//DELETE {url}/api/photos/:PhotoId
DELETE {url}/api/photos/1
  ```
 
> **Success Code** : `200`

> **Success Response** : 

    {message: "Photo erfolgreich gelöscht"}
 
> **Error Code:** : `404`

> **Error Response** : 

    {message: "Photo mit id=${id} wurde nicht gefunden!"}

> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}

# My Friends

## Alle Freundschaften zum User

> **Sample Call** :

 ```javascript
GET {url}/api/friendships
  ```
 
> **Success Code** : `200`

> **Success Response** : 

    [
       {
            "id": 1,
            "accepted": false,
            "first_move": 2,
            "user1_id": 1,
            "user2_id": 2
        }
    ]
 
> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}

## User mit Username finden

> **Sample Call** :

 ```javascript
//GET {url}/api/users/search/:username
GET {url}/api/users/search/michelle
  ```
 
> **Success Code** : `200`

> **Success Response** : 

    [
        {
            "username": "michelle",
            "profile_picture": "app\\profilePics\\161080472003750-Beautiful-and-Minimalist-Presentation-Backgrounds-02.jpg"
        }
    ]
 
> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}

## Freundschaft hinzufügen

> **Sample Call** :

 ```javascript
//POST {url}/api/friendships/:friendId
POST {url}/api/friendships/1
  ```
 
> **Success Code** : `201`

> **Success Response** : 

    {
        "message": "Freundschaft erfolgreich erstellt"
    }

> **Error Code:** : `400`

> **Error Response** : 

    {
        message: "Freundschaft existiert bereits!"
    }

    {
        "message": "Ids müssen unterschiedlich sein!"
    }

    {
        "message": "Content can not be empty!"
    }

> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}

## Freundschaft akzeptieren

> **Sample Call** :

 ```javascript
//PUT {url}/api/friendships/:friendId
PUT {url}/api/friendships/1
  ```
 
> **Success Code** : `200`

> **Success Response** : 

    {
        "message": "Freundschaft erfolgreich akzeptiert."
    }
 
> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}


## Freundschaft löschen

> **Sample Call** :

 ```javascript
//DELETE {url}/api/friendships/:friendId
DELETE {url}/api/friendships/1
  ```
 
> **Success Code** : `200`

> **Success Response** : 

    {
        "message": "Freundschaft wurde erfolgreich gelöscht!"
    }
 
> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}

# Einstellungen

## User Daten zum User

> **Sample Call** :

 ```javascript
GET {url}/api/users/info
  ```
 
> **Success Code** : `200`

> **Success Response** : 

    {
        "username": "mike",
        "email": "mike99@email.de",
        "profile_picture": "Link zum DefaultBild"
    }
 
> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}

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

    {
        message: "Username erfolgreich erneuert."
    }
 
> **Error Code:** : `404`

> **Error Response** : 

    {message: "Kein Username gegeben!"}

> **Error Code:** : `409`

> **Error Response** : 

    {message: "Username bereits vergeben."}

> **Error Code:** : `500`

> **Error Response** : 

    {message: "Some error occurred while updating."}


## Profilbild ändern

> **Sample Call** :

 ```javascript
//PATCH {url}/api/users/updateProfilePicture
 {
    "photo_link": "examplefile.png",
     "userId": "UserToken"
}
  ```
 
> **Success Code** : `200`

> **Success Response** : 

    {message: "Profilbild erfolgreich erneuert"}
 
> **Error Code:** : `400`

> **Error Response** : 

    {message: "content cannot be empty!"}

> **Error Code:** : `500`

> **Error Response** : 

    {message: "Some error occurred while updating the ProfilePicture"}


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

    {
        message: "Password erfolgreich erneuert."
    }
 
> **Error Code:** : `400`

> **Error Response** : 


    {
        "message": "Password has to have at least 8 characters"
    }

> **Error Code:** : `401`

> **Error Response** : 

    {message: "Current password is incorrect"}

> **Error Code:** : `500`

> **Error Response** : 

    {message: "Some error occurred while updating."}

## User löschen

> **Sample Call** :

 ```javascript
DELETE {url}/api/users/deleteUser
  ```
 
> **Success Code** : ``

> **Success Response** : 

    {
        message: "User erfolgreich gelöscht"
    }

> **Error Code:** : `500`

> **Error Response** : 

    {message: "Could not delete User"}

## Alle Photos von User löschen
> **Sample Call** :

 ```javascript
//DELETE {url}/api/photos/deleteAllPhotos/
  ```
> **Success Code** : `200`

> **Success Response** : 

    {message: "Photos erfolgreich gelöscht"}
 
> **Error Code:** : `500`

> **Error Response** : 

    {message: "Fehler beim Auslesen der Photos des Users"}

