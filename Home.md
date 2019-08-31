## Requirements

- Rails 6.0.0
- Vue 2.6.10
- Vuetify 1.5.18
- PostgreSQL 9.6.2
- Docker / Docker Compose (optional)
- ngrok (optional)

Since shopify requires a HTTPS connection, you will need to use a tunneling service like [ngrok](https://ngrok.com/) or modify your `/etc/hosts` and use some self-signed credentials like [server certificate](https://github.com/fightforthefuture/digital-climate-strike-shopify/blob/master/server.crt) and [server key](https://github.com/fightforthefuture/digital-climate-strike-shopify/blob/master/server.key).
I will assume you will use `ngrok` since it's easier.

## Development Shop and Develop App

You will need a development shop where you will install the app and a development app where your code will live.
To do that, look for the tutorials in [Shopify Developers](https://developers.shopify.com/).

## Whitelisting your address
In your app setup in shopify, you will need to whitelisted your web address. With `ngrok` you will have your https address, copy and paste to whitelist it. This is also used for the OAuth authentication, for example

```
https://digital-climate-strike-shopify-app.ngrok.io/auth/shopify/callback
```

That's an example of a whitelisted web address for your development app.

## Setting up your local app
Docker makes my life easier so i will assume you use it to. First, compile the docker image:

```
$ docker-compose build
```

then setup the db:

```
$ docker-compose run --rm backend bundle exec rails db:setup
```

and finally start your app:

```
$ docker-compose up -d backend
```

In a few seconds you can check for `/login` page, in my case `https://digital-climate-strike-shopify-app.ngrok.io/login`. You will see an input. In there you can type the address of your development shop and see
the whole oauth process happens. Once it finishes, you will see the app running, a simple form for updating the custom variables for the widget.


