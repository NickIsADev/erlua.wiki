# Getting Started with ERLua
To get started with ERLua, you need to first install the library using Lit:
```sh
$ lit install NickIsADev/erlua
```

Next, we need to initialize ERLua, using 
```lua
local erlua = require("erlua")
```

If you have a Global Key provided by PRC, you can initialize it with:
```lua
erlua:SetGlobalKey("Your global key")
```
Additionally, you can use your Global Key on individual requests, usually the second or third parameter.

Now, we need to declare our ER:LC API key. We can do so on individual requests, or, we can set a default API key.

Setting a default API key:
```lua
erlua:SetAPIKey("Your API key")
```



# Requests/Functions
ERLua provides some custom functions, which are not actual endpoints of the https://api.policeroleplay.community. **Endpoint** functions are functions that grab data directly from the endpoint and return the response. **Custom** functions are functions that grab data from Endpoint functions, process that data, format it/modify it to fit the function's purpose, and return the processed data. An example of an Endpoint function is `erlua.Server()`, and a Custom function example could be `erlua.TrollUsernames()`.

Parameters beginning with a question mark indicate that it is *optional*.

**To take a look at what one of the functions returns, it is heavily recommended to use pretty-print (built into Luvit, `p()`) to view the responses of these functions. For example, you can do `p(erlua.Players(apikey))` to see the response.**

## Endpoints
`erlua.Server(apikey, ?globalkey)`
> *This method returns the server information, or an [Error](https://github.com/NickIsADev/erlua/wiki/Error).*

`erlua.Players(apikey, ?globalkey)`
> *This method returns an array of players, or an [Error](https://github.com/NickIsADev/erlua/wiki/Error).*

`erlua.Vehicles(apikey, ?globalkey)`
> *This method returns an array of vehicles spawned in-game, or an [Error](https://github.com/NickIsADev/erlua/wiki/Error).*

## Customs
`erlua.TrollUsernames(apikey, ?globalkey)`
> *This method returns an array of players who have a Username starting with `all` or `others`, or an [Error](https://github.com/NickIsADev/erlua/wiki/Error).*

`erlua.NotInDiscord([Guild](<https://github.com/Sinisterrectus/Discordia/wiki/Guild>), apikey, ?globalkey)`
> *This method returns an array of players who were not found in the specified [Guild](<https://github.com/Sinisterrectus/Discordia/wiki/Guild>), or an [Error](https://github.com/NickIsADev/erlua/wiki/Error).*