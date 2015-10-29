# GuildHubV3 Documentaion

# Oauth [/oauth]

## Get Token [POST /token]
Gets the OAuth token required in order to access the API methods, and identify the user making requests.

### Parameters
* grant_type 	-	text	-	token grant method (password)
* client_id	-	text	-	client's id (clientapp)
* client_secret	-	text	-	client's secret (secret)
* username	-	text	-	user's name
* password	-	text	-	user's password
* scope		-	text	-	scope of access (read&write)
* refresh_token -	text	-	client's refresh token

### Request
* Headers
** Authorization: Bearer SECRETCODE==

* Body
** None

### Response (application/json) 200
* Body
	{
  		"access_token": "ACCESS_TOKEN_UUID",
  		"token_type": "bearer",
  		"refresh_token": "REFRSH_TOKEN_UUID",
  		"expires_in": 43199,
  		"scope": "read write"
	}