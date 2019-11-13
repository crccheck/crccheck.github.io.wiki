Background reading:

## Which header to use?
`X-Request-ID` seems to be the most popular

* Heroku https://devcenter.heroku.com/articles/http-request-id

## Annotate request object?
`req.id`

## Logging
In JSON logs, have a `req_id` field. From Bunyan: https://github.com/trentm/node-bunyan#recommendedbest-practice-fields

## See also

Cloudflare RayID