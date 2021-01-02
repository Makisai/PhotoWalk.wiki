# Setup


# Route Overview
 1. [Landing](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#landing)
 2. [Start](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#start)
 3. [Photowalk Overview](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photowalk-overview)
 4. [Photowalk Detail](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#photowalk-detail)
 5. [My Photos](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#my-photos)
 6. [My Friends](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#my-friends)
 7. [Einstellung](https://github.com/Makisai/PhotoWalk/wiki/API-Documentation#einstellungen)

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

## Ein Photowalk Details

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

