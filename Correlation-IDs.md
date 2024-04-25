Background reading:

## Which HTTP header to use?
`X-Request-ID` seems to be the most popular

* Heroku https://devcenter.heroku.com/articles/http-request-id

## Annotate request object?
`req.id`

## Logging
In JSON logs, have a `req_id` field. From Bunyan: https://github.com/trentm/node-bunyan#recommendedbest-practice-fields

## See also

Cloudflare RayID

## What type of ID to use?

The ideal id would have some information about the provenance of the ID

* time
* what service generated it
* easy to implement (generate in VCL, Nginx)

* UUID v1 - has time component
* UUID v5 - random
