| url        | method      | payload  | return | desc|
| ------------- |-------------| -----|---|---|
| /newRoom | POST | {roomName, roomDesc, anchorIP} | roomID | create a new room |

socket:

server:

| on | payload | desc |
|---|---|---|
|"new roomID"|{roomID, IP}|open a new room|
|"join roomID"|{roomID, IP}|join an exist room|

client:

| on | payload | desc |
|---|---|---|
|"audience change"|[IP]|get updated audience list|