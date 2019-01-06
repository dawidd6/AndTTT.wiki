Every message as byte array (request or response) is prepended with 4 additional bytes which contain the size of message.

So one needs to create a 4 bytes array, read from socket to it, create a new byte array of size one just read and then read the rest from socket.