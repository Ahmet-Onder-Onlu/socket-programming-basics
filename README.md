# Socket Programming Basics

Short Python examples that show how TCP sockets connect, listen, send and receive data, using only the standard library.

| File | Description |
|---|---|
| `Socket.py` | Connects to a web server and sends a raw HTTP request |
| `User1.py` | Waits for a message on port 65431, then replies to User 2 |
| `User2.py` | Sends a message to User 1, then waits for the reply on port 65432 |

## Running

Start the two users in separate terminals, `User1.py` first:

```bash
python User1.py
```

```bash
python User2.py
```

`Socket.py` runs on its own and needs an internet connection:

```bash
python Socket.py
```

For a larger example built on the same ideas, see [web-server](https://github.com/Ahmet-Onder-Onlu/web-server).
