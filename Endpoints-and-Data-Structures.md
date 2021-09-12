All available endpoints are available in the [Swagger Docs](https://swagger.lattr.app).

Data Structures:

## domain.Token

* createdAt	string       generated
* id	        integer      generated
* modified	timestamp    generated
* token	        string       generated
* name	        string       required
* scopes	[]           required
* validity      integer      optional
* expiry	timestamp    calculated

All generated values will be ignored if provided in a request payload, for creating a token you need to provide the name and scopes, see [Tokens and Scope](/RemeJuan/lattr/wiki/Tokens-and-Scopes) for available scopes.

Validity can optionally be provided in hours, if not, the env value will be set for caclulating expiry date.

## domain.Tweet

* createdAt	timestamp    generated
* id	        integer      generated
* modified	timestamp    generated
* status	string       calculated
* message	string       required
* postTime	timestamp    required
* userId	timestamp    optional

These are used both on the `tweets` and `webhook` endpoints, tweets is intended for manual creation and management, whereas webhooks are intended for usage byt 3rd parties like IFTTT.

In the case of webhooks, only `message` is required, as the rest is automatically calculated.

When provided a valid timestamp is required, example: `2022-09-09T10:29:07.559636Z`.

Currently the UserID is used as an identifier, which you could use to distinguish between personal or autoamted tweets, if you connected IFTTT up, then you could set use as "IFTTT" as an example.