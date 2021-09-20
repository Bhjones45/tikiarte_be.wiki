## Auth Endpoint

* Find or Create By Endpoint: `post /api/v1/sessions/create`

  * Need:
    ```ruby
    {
      director: {
        email: 'email',
        token: 'token',
        google_id: 'google_id'
      }
    }
    ```

  * Response:
    ```json
    {
      "data": {
        "id": "director.id",
        "type": "director",
        "attributes": {
          "email": "director.email",
          "token": "director.token",
          "google_id": "director.google_id"
        }
      }
    }
    ```

## Director Endpoints

* Find Director Endpoint: `get /api/v1/directors/:director_id`

  * Need: Just the `:director_id` in the uri

  * Response:
    ```json
    {
      "data": {
        "id": "2",
        "type": "director",
        "attributes": {
          "email": "dbrophy720@gmail.com",
          "token": "1234234",
          "google_id": "64563456"
        }
      }
    }
    ```

## Director's Artists Endpoints

* Create Director's Artists Endpoint: `post /api/v1/directors/:director_id/artists`

  * Need: The :director_id in the uri as well as following:
    ```ruby
    {
      artist: {
        username: 'username',
        password: 'password'
      }
    }
    ```

  * Response:
    ```json
    {
      "data": {
        "id": "1",
        "type": "artist",
        "attributes": {
          "username": "satan",
          "password_digest": "ijlsfn9348htr9p8whrgt8sd",
          "director_id": "2"
        }
      }
    }
    ```
* Get all Director's Artists Endpoint: `get /api/v1/directors/:director_id/artists`

  * Need: Just the `:director_id` in the uri

  * Response:
    ```json
    {
      "data": {
        "id": "2",
        "type": "director_artist",
        "attributes": {
          "email": "jacobmarcareer@gmail.com",
          "token": "66666",
          "google_id": "12345",
          "artists": [
            {
              "id": 1,
              "username": "satan",
              "password_digest": "$2a$12$2s0flg/3kZsGxP0FKhUCVewY9uRPk5oPygtDbuku6xyPBxP8bAtBO",
              "director_id": 2,
              "created_at": "2021-09-18T01:11:55.627Z",
              "updated_at": "2021-09-18T01:11:55.627Z"
            },
            {
              "id": 2,
              "username": "medusa",
              "password_digest": "$2a$12$4ukcW0KCCDelglicO34ErOPGuuAd7kch23Iy911lSRVnIm.lxjUAm",
              "director_id": 2,
              "created_at": "2021-09-18T01:11:55.907Z",
              "updated_at": "2021-09-18T01:11:55.907Z"
            },
            {
              "id": 3,
              "username": "xena",
              "password_digest": "$2a$12$yhUaag9hOklpRseTx65wf.CilzbBUWsy/kPicHtDcb6RTVU5L/exu",
              "director_id": 2,
              "created_at": "2021-09-18T01:11:56.181Z",
              "updated_at": "2021-09-18T01:11:56.181Z"
            }
          ]
        }
      }
    }
    ```
* Get Director's Artist Endpoint: `get /api/v1/directors/:director_id/artists/:id`

  * Need: Just the `:director_id` and `:id` in the uri

  * Response:
    ```json
    {
      "data": {
        "id": ":id",
        "type": "artist",
        "attributes": {
          "username": "username",
          "password_digest": "password digest",
          "director_id": ":director_id"
        }
      }
    }
    ```
* Update Director's Artist Endpoint: `get /api/v1/directors/:director_id/artists/:id`

  * Need: The `:director_id` and `:id` in the uri as well as:
    ```ruby
    {
      artist: {
        username: 'username'
      }
    }
    ```
    OR
    ```ruby
    {
      artist: {
        password: 'password'
      }
    }
    ```
    OR
    ```ruby
    {
      artist: {
        username: 'username',
        password: 'password'
      }
    }
    ```

  * Response:
    ```json
    {
      "data": {
        "id": "1",
        "type": "artist",
        "attributes": {
          "username": "Updated username if updated",
          "password_digest": "Updated digest if password updated",
          "director_id": "2"
        }
      }
    }
    ```
* Delete Director's Artist Endpoint: `delete /api/v1/directors/:director_id/artists/:id`

  * Need: Just the `:director_id` and `:id` in the uri

  * Response: Response will not return anything in the body, only a `204` for the status code

## Error Handling

* If making any endpoint call for a record that does not exist (example: `get /api/v1/directors/1/artists/5` when an artist with id of `5` does not exist), the following will always be returned as a JSON object:
  ```json
  {
    "errors": "Unable to find record"
  }
  ```
  Status code for the above response will always be a `404`