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
        "id": "director.id",
        "type": "director",
        "attributes": {
          "email": "director.id",
          "token": "director.token",
          "google_id": "director.google_id"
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
        "id": "artist.id",
        "type": "artist",
        "attributes": {
          "username": "artist.username",
          "password_digest": "artist.password_digest",
          "director_id": "director.id"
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
        "id": "director.id",
        "type": "director_artist",
        "attributes": {
          "email": "director.email",
          "token": "director.token",
          "google_id": "director.google_id",
          "artists": [
            {
              "id": "artist1.id",
              "username": "artist1.username",
              "password_digest": "artist1.password_digest",
              "director_id": "director.id",
              "created_at": "artist1.created_at",
              "updated_at": "artist1.updated_at"
            },
            {
              "id": "artist2.id",
              "username": "artist2.username",
              "password_digest": "artist2.password_digest",
              "director_id": "director.id",
              "created_at": "artist2.created_at",
              "updated_at": "artist2.updated_at"
            },
            {
              "id": "artist3.id",
              "username": "artist3.username",
              "password_digest": "artist3.password_digest",
              "director_id": "director.id",
              "created_at": "artist3.created_at",
              "updated_at": "artist3.updated_at"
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
        "id": "artist.id",
        "type": "artist",
        "attributes": {
          "username": "Updated username if updated",
          "password_digest": "Updated digest if password updated",
          "director_id": "director.id"
        }
      }
    }
    ```
* Delete Director's Artist Endpoint: `delete /api/v1/directors/:director_id/artists/:id`

  * Need: Just the `:director_id` and `:id` in the uri

  * Response: Response will not return anything in the body, only a `204` for the status code


## Artist Image Endpoints

* Create Artist Image Endpoint: `post /api/v1/artists/:artist_id/images`

  * Need: The `artist_id` in the uri as well as:

    ```ruby
    {
      title: 'status',
      description: 'description',
      image: 'signed_blob_id'
    }
    ```

  * Response:
    ```json
    {
      "data": [
       {
        "id": "image1_id",
        "type": "image",
        "attributes": {
           "status": "image1.status",
           "description": "image1.description",
           "tags": "image1.tag",
           "title": "image1.title",
           "artist_id": "artist.id",
           "upload_url": "upload_url",
          }
        }
    ```

* Get all Artist's Images Endpoint: `get /api/v1/artists/:artist_id/images`

  * Need: Just the `:artist_id` in the uri

  * Response:
    ```json
    {
      "data": [
       {
        "id": "image1_id",
        "type": "image",
        "attributes": {
           "status": "image1.status",
           "description": "image1.description",
           "tags": "image1.tag",
           "title": "image1.title",
           "artist_id": "artist.id",
           "upload_url": "upload_url",
          }
        },
        {
        "id": "image2_id",
        "type": "image",
        "attributes": {
           "status": "image1.status",
           "description": "image1.description",
           "tags": "image1.tag",
           "title": "image1.title",
           "artist_id": "artist.id",
           "upload_url": "upload_url",
          }
        },
        {
        "id": "image3_id",
        "type": "image",
        "attributes": {
           "status": "image1.status",
           "description": "image1.description",
           "tags": "image1.tag",
           "title": "image1.title",
           "artist_id": "artist.id",
           "upload_url": "upload_url",
          }
        }
      ]
    }
    ```

* Update Artist Image Endpoint: `get /api/v1/artists/:id/images/:id`

  * Need: The `:artist_id` and `:id` in the uri as well as any/all of the following:
    ```ruby
    {
      image: {
        status: 'status',
        description: 'description',
        tags: 'tag',
        title: 'title'
      }
    }
    ```

  * Response:
    ```json
    {
      "data": {
        "id": "image_id",
        "type": "image",
        "attributes": {
          "status": "Updated status if updated",
          "description": "Updated description if description updated",
          "tags": "Updated tags if tags updated",
          "title": "Updated title if title updated",
          "artist_id": "artist_id"
        }
      }
    }
    ```
* Delete Artist's Image Endpoint: `delete /api/v1/artists/:id/images/:id`

  * Need: Just the `:artist_id` and `:id` in the uri

  * Response: Response will not return anything in the body, only a `204` for the status code


## Inspiration Station Endpoint

* Get random Inspiration Station image url: `get /api/v1/inspiration`

  * Need: Just call on the endpoint

  * Response:
  ```json
  { "data": { "url": "url" } }
  ```

## Public Gallery Endpoint

* Get All Public Gallery Images: `get /api/v1/public_gallery`

  * Need: Just call on the endpoint

  * Response:
  ```json
  {
    "data": [
      {
        "id": "26",
        "type": "public_gallery",
        "attributes": {
          "status": "public",
          "tags": "tag",
          "title": "panda",
          "description": "To answer power with power, the Jedi way this is",
          "artist_id": 26
        }
      },
      {
        "id": "25",
        "type": "public_gallery",
        "attributes": {
          "status": "public",
          "tags": "tag",
          "title": "camel",
          "description": "Difficult to see. Always in motion is the future...",
          "artist_id": 25
        }
      },
      {
        "id": "24",
        "type": "public_gallery",
        "attributes": {
          "status": "public",
          "tags": "tag",
          "title": "kangaroo",
          "description": "Through the Force, things you will see. Other places. The future - the past. Old friends long gone.",
          "artist_id": 24
        }
      },
    ]
  }
  ```

## Error Handling

* If making any endpoint call for a record that does not exist (example: `get /api/v1/directors/1/artists/5` when an artist with id of `5` does not exist), the following will always be returned as a JSON object:
  ```json
  {
    "errors": "Unable to find record"
  }
  ```
  Status code for the above response will always be a `404`
