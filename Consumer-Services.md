#### GET /consumer
This service returns the Consumer associated with the bearer token.  It requires role User.

The service does not return the credentials stored in the database, they are masked with a "hidden" value.

    GET /consumer HTTP/1.1
    Authorization: bearer my_token
    Accept: */*
    Accept-Encoding: gzip,deflate,sdch
    Accept-Language: en-US,en;q=0.8

200 Ok

    HTTP/1.1 200 OK
    Content-Type: text/plain; charset=utf-8
    Content-Length: 125
    {
      "id" : 486,
      "appId" : 956,
      "name" : "Pioneer Co",
      "key" : "hidden",
      "secret" : "hidden",
      "roles" : [ "user" ]
    }