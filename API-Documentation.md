# Setup


# Route Overview
* [Landing](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#landing)
  * [Registrierung](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#registrierung)
  * [Login (Local)](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#login-lokal)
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
  * [Photo löschen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photo-loeschen)
* [My Photos](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#my-photos)
  * [Alle Photos zum User](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#alle-photos-zum-user)
  * [Photo löschen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photo-loeschen)
* [My Friends](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#my-friends)
  * [Alle Freundschaften zum User](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#alle-freundschaften-zum-user)
  * [User mit Username finden](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#user-mit-username-finden)
  * [Freundschaft hinzufügen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#freundschaft-hinzufügen)
  * [Freundschaft akzeptieren](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#freundschaft-akzeptieren)
  * [Freundschaft löschen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#freundschaft-loeschen)
* [Einstellung](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#einstellungen)
  * [User Daten zum User](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#user-daten-zum-user)
  * [Username ändern](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#username-aendern)
  * [Profilbild ändern](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#profilbild-aendern)
  * [Password ändern](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#password-aendern)
  * [User löschen](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#user-loeschen)

# Landing

##   Registrierung

* **URL**

  api/users/register

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Body/Data Params**

     **Required:**
 
   `username=[String]`

   `email=[String]`

   `password=[String]`

   `password2=[String]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ message: "User erfolgreich registriert" }`
 
* **Error Response:**

  * **Code:** 400 <br />
    **Content:** `{ error : "Password muss mindestens 8 Zeichen haben" }`

    **Content:** `{ error : "Passwörter stimmen nicht überein" }`

* **Sample Call:**

 ```javascript
    $.ajax({
      url: "/users/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

##   Login (Lokal)

* **URL**

  api/users/login

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Body/Data Params**

     **Required:**

   `email=[String]`

   `password=[String]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ message: "User erfolgreich eingeloggt" }`
 
* **Error Response:**

  * **Code:** 401 <br />
    **Content:** `{ error : "E-Mail oder Password nicht korrekt" }`

* **Sample Call:**

 ```javascript
    $.ajax({
      url: "/users/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

##   Login (Google)

##   Login (Facebook)

##   Logout

* **URL**

  api/users/logout

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Body/Data Params**

     **Required:**
 
   `token=[String]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ message: "User erfolgreich ausgeloggt" }`
 
* **Error Response:**

* **Sample Call:**

 ```javascript
    $.ajax({
      url: "/users/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

# Start

## Letzter Photowalk

# Photowalk Overview

## Alle Photowalks

## Bearbeitete Photowalks

# Photowalk Detail

## Photowalk Details lesen

## Alle Photos zum Photowalk

## Photo hochladen

## Photo löschen

# My Photos

## Alle Photos zum User

## Photo löschen

# My Friends

## Alle Freundschaften zum User

## User mit Username finden

## Freundschaft hinzufügen

## Freundschaft akzeptieren

## Freundschaft löschen

# Einstellungen

## User Daten zum User

## Username ändern

## Profilbild ändern

## Password ändern

## User löschen

