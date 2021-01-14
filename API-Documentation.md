# Route Overview
* [Landing](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#landing)
  * [Registrierung](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#registrierung)
  * [Login (Lokal)](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#login-lokal)
  * [Logout](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#logout)
* [Start](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#start)
  * [Letzer Photowalk](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#letzter-photowalk)
* [Photowalk Overview](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photowalk-overview)
  * [Alle Photowalks](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#alle-photowalks)
  * [Bearbeitete Photowalks](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#bearbeitete-photowalks) 
* [Photowalk Detail](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photowalk-detail)
  * [Photowalk Detail lesen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photowalk-details-lesen)
  * [Alle Photos zum Photowalk](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#alle-photos-zum-photowalk)
  * [Photo hochladen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photo-hochladen)
  * [Photo löschen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photo-löschen)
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

# Landing

##   Registrierung  

> **Sample Call** :

 ```javascript
POST {url}/api/users/register

{
     "username":"michelle99",
     "email":"michelle99@email.de",
     "password":"supergeheim",
     "password2":"supergeheim"
}
  ```
 
> **Success Code** : `200`

> **Sucess Response** : 

    {message: "User erfolgreich registriert"}
 
> **Error Code:** : `400`

> **Error Response** : 

    {message: "Password muss mindestens 8 Zeichen haben"}


##   Login (Lokal)

> **Sample Call** :

 ```javascript
POST {url}/api/users/login

{
     "email":"michelle99@email.de",
     "password":"supergeheim"
}
  ```
 
> **Success Code** : `200`

> **Sucess Response** : 

    {message: "User erfolgreich eingeloggt"}
 
> **Error Code:** : `401`

> **Error Response** : 

    {message: "E-Mail oder Password nicht korrekt"}

##   Login (Google)

##   Login (Facebook)

##   Logout

> **Sample Call** :

 ```javascript
POST {url}/api/users/logout

{
    "token":"xxxx-xxxx-xxxx-xxxx"
}
  ```
 
> **Success Code** : `200`

> **Sucess Response** : 

    {message: "User erfolgreich ausgeloggt"}

# Start

## Letzter Photowalk

# Photowalk Overview

## Alle Photowalks

> **Sample Call** :

 ```javascript
    GET {url}/api/photowalks
  ```
 
> **Success Code** : `200`

> **Sucess Response** : 

    [
        {
           "id":"1",
           "name":"Photowalk 1",
           "length":"3.5",
           "region":"Hafencity",
           "route":"route1/link"   
        },
        {
           "id":"2",
           "name":"Photowalk 2",
           "length":"2.7",
           "region":"Innenstadt",
           "route":"route2/link"   
        } 
    ]

> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}

## Bearbeitete Photowalks

# Photowalk Detail

## Photowalk Details lesen

> **Sample Call** :

 ```javascript
//GET {url}/api/photowalks/:PhotowalkId
GET {url}/api/photowalks/2
  ```
 
> **Success Code** : `200`

> **Sucess Response** : 

    {
      "id":"1",
      "name":"Photowalk 1",
      "length":"3.5",
      "region":"Hafencity",
      "route":"route/link",
      "description":"Lorem ipsum dolor sit amat.",
      "challenges": 
       [
           {
                "id": 1,
                "description": "Challenge 1 Description",
                "photowalkId": 1
            },
            {
                "id": 2,
                "description": "Challenge 2 Description",
                "photowalkId": 1
            }
       ]
      
    }
 
> **Error Code:** : `500`

> **Error Response** : 

    {message: "Fehler beim Auslesen des Photowalks mit id = 1"}

> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}

## Alle Photos zum Photowalk

## Photo hochladen

> **Sample Call** :

 ```javascript
//POST {url}/api/photos/
 {
    "photo_link": "examplefile.png",
     "challengeId": "1",
     "userId": "UserToken"
}
  ```
 
> **Success Code** : `200`

> **Sucess Response** : 

    {message: "Photo erfolgreich hochgeladen"}
 
> **Error Code:** : `400`

> **Error Response** : 

    {message: "content cannot be empty!"}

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

> **Sucess Response** : 

    {message: "Photo erfolgreich gelöscht"}
 
> **Error Code:** : `404`

> **Error Response** : 

    {message: "Photo mit id=${id} wurde nicht gefunden!"}

> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}

# My Photos

## Alle Photos zum User

> **Sample Call** :

 ```javascript
//GET{url}/api/photos/user/UserId
GET {url}/api/photos/user/3
  ```
 
> **Success Code** : `200`

> **Sucess Response** : 

    [
      {
        "id": 3,
        "photo_link": "link/photo2",
        "challengeId": 1,
        "userId": 2,
        "likeCount": "2"
      },
      {
        "id": 6,
        "photo_link": "link/photo5",
        "challengeId": 1,
        "userId": 2,
        "likeCount": "0"
      }
    ]
 
> **Error Code:** : `500`

> **Error Response** : 

    {message: "Fehler beim Auslesen der Photos mit Userid = 3"}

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

> **Sucess Response** : 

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
//GET {url}/api/friendships/:UserId
GET {url}/api/friendships/1
  ```
 
> **Success Code** : `200`

> **Sucess Response** : 

    {}
 


## User mit Username finden

## Freundschaft hinzufügen

## Freundschaft akzeptieren

## Freundschaft löschen

# Einstellungen

## User Daten zum User

## Username ändern

## Profilbild ändern

> **Sample Call** :

 ```javascript
//PATCH {url}/api/user/:userid/settings
 {
    "photo_link": "examplefile.png",
     "userId": "UserToken"
}
  ```
 
> **Success Code** : `200`

> **Sucess Response** : 

    {message: "Profilbild erfolgreich erneuert"}
 
> **Error Code:** : `400`

> **Error Response** : 

    {message: "content cannot be empty!"}

> **Error Code:** : `401`

> **Error Response** : 

    {message: "Unauthorized"}


## Password ändern

## User löschen

