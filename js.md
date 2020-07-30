##test js

```js
var janus = null;
var server = "wss://janus-demo.matrixapl.net:8989/janus";
var turn = "turn:turn.matrixapl.net:3478";
var sfu = null;
var room = 1234;
var publisherId = 1234567890;
var privateId = 987654321;

function janusError(err) {
    console.log("!!! Janus error " + err);
}

function webrtcDriver() {

```