# The Easiest Way

The advantage of this method is that you don't have to wait for the client to build every time you start the server.

1. Build the client (only required during first setup, or when you git pull new code)
```
npm run build
```

2. Run the server
```
npm start
```
You can also specify the port via the `PORT` environment variable.
```
PORT=8080 npm start
```