Welcome to the Typin-Strikin-Robots wiki!

### Multiplayer Functionality
Once a simultaneous start was established, we then needed information to be passed between each user such as health bar status and WPM.  However, only users in that specific game room should receive that information.  We decided the simplest approach would be to transmit data from the server side by using dynamic rooms, where each room depended on the incoming data.

```js
let gameRooms = {};
let socketList = {};
let twoPlayers;

io.on('connection', socket => {
    socket.on("gameRoom", data => {
        if (!gameRooms[data.gameRoomId]) gameRooms[data.gameRoomId] = [data.myUserId];
        if (!gameRooms[data.gameRoomId].includes(data.myUserId)) gameRooms[data.gameRoomId].push(data.myUserId)
        gameData = data;
        gameData["players"] = gameRooms[data.gameRoomId];
        io
            .emit(gameData.gameRoomId, gameData)
    })


    socket.on("waitingRoom", data => {
        let gameRoomData = {
            gameRoomId: data.gameRoomId,
            players: gameRooms[data.gameRoomId]
        }
        io.emit("waitingRoom", gameRoomData);
    })
});
```

### Simultaneous Start Functionality
A challenge we ran into was starting a game simultaneously for both players as soon as the second player joined the room.  With our initial logic, the second player to join the room would be able to start immediately since they already had knowledge of the first person that created the room.  The issue was finding a way to let the first player know a second player has joined.  Thus Socket.IO.  By recording each connected socket in the backend and mapping it to the specific gameroomID, we were able to accurately communicate when a second player has joined a specific game room without affecting other game rooms going on in the background.
```js
  openSocket() {
    this.state.socket.on("waitingRoom", gameRoomData => {
      let twoPlayersInRoom = gameRoomData.players.length === 2;
      let thisGameRoom = this.props.activeGameRoom.id === gameRoomData.gameRoomId;
      if (twoPlayersInRoom && thisGameRoom) {
        this.props.fetchActiveGameRoom(this.props.activeGameRoom.id)
      }
    })
    let data = {
      gameRoomId: this.props.activeGameRoom.id,
      myUserId: this.props.currentUser.id,
    }
    this.state.socket.emit("waitingRoom", data);
  }
```

