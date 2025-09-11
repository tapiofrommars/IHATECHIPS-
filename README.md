<!DOCTYPE html>
<html>
<head>
    <title>Chat Room</title>
</head>
<body>
    <h2>Chat with Friends</h2>
    <ul id="messages"></ul>
    <input id="m" autocomplete="off" /><button>Send</button>

    <script src="/socket.io/socket.io.js"></script>
    <script>
        var socket = io();
        document.querySelector("button").onclick = () => {
            let msg = document.getElementById("m").value;
            socket.emit("chatMessage", msg);
            document.getElementById("m").value = "";
        };

        socket.on("chatMessage", (msg) => {
            let item = document.createElement("li");
            item.textContent = msg;
            document.getElementById("messages").appendChild(item);
        });
    </script>
</body>
</html>