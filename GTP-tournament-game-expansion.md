# Proposed GTP tournament game expansion ver 0.1

## Intent

To see the readings and evaluations of both sides in Go AI tournaments and CGOS.

## Existing implementation

### Leela Zero

Added as GTP extension to Leela Zero for displaying readings in Lizzie.
The `lz-genmove_analyze` command returns `=[ID]` immediately as a response and notifies readings and moves after the search is finished.

The `lz-analyze` command is in analysis mode, and the readings are periodically notified.
The analysis mode is terminated when another GTP command is received.

The response is based on [UCI protocol](http://wbec-ridderkerk.nl/html/UCIProtocol.html).

Implementation by bittsitt
[Extend GTP to add support for displaying real time winrates and variations](https://github.comleela-zero/leela-zero/pull/1388)

GTP command format
`lz-genmove-analyze <color> <interval in centis>`

The actual response format has been changed from the pull request documentation and is
`info <attribute name1> <attribute value1> <attribute name2> <attribute value2> ... `

- move: coordinate (GTP formant)
- visits: number
- winrate: [0, 10000]
- prior: prior policy [0, 10000]
- lcb: [0, 10000]
- pv: Arary of coordinates (GTP format)

### KataGo

KataGo implements `kata-genmove_analyze` and `kata-analyze` as GTP extensions.

The basic behavior follows `lz-genmove_analyze` and `lz-analyze`.
KataGo-specific information such as score and ground information, which Leela Zero did not support, are added.

- winrate: [0.0, 1.0]
- prior: prior policy [0.0, 1.0]
- lcb: [0.0, 1.0]
- utility
- scoreMean
- scoreStdev
- scoreLead
- scoreSelfplay
- utilityLcb
- weight
- isSymmetryOf
- order
- pvEdgeVisits
- movesOwnership
- movesOwnershipStdev
- ownership
- ownershipStdev

[KataGo GTP Extensions](https://github.com/lightvector/KataGo/blob/master/docs/GTP_Extensions.md)

### shogi-server extension

This extension is used in computer Shogi to show evaluation value graphs and PV in Floodgate and denryu-sen (世界将棋AI 電竜戦) games.

[Extension to record evaluation values and yomisuji](http://shogi-server.osdn.jp/protocol.html#record-pv)

This is implemented in the form of a comment sent by the client to the server when the client sends a move in the CSA protocol.

`+7776FU,'jouseki`.

In this case, a comment in a specific format starting with `**` is interpreted as a space-separated record of the evaluation value and the readings.
`+7776FU,'** 30 -3334FU +2726FU`

## Proposed Extension.

- Extended command switching by `list_commands` is used in KGS/GoGui/Lizzie and other extended support, so it should be followed.
- GTP multi-line send/receive is also used in `list_commands` `final_status_list` `showboard`, so it is expected to be less problematic for both server and client.
- Tentatively add `ext-genmove_analyze` based on `lz-genmove_analyze` specification.
- cgos clients and GTP-NNGS bridges will use `list_commands` to determine if they support extensions.
- For software that supports extended commands, use `ext-genmove_analyze` instead of `genmove` to request them to start.

## Considerations.
- Support `lz-genmove_analyze` interval and `lz-analyze` for real-time read notifications?
  - The initial version does not support interval, only `ext-genmove_analyze <color>`.
- Should we follow LeelaZero and KataGo in sending attributes or minimize them? 1.
  1. move, pv, winrate
  2. score, ownership, lcb, ucb, visits
  3. ...
- Generalize so that different attributes can be sent?
  - Especially PV is currently space-delimited, so it is not possible to send arbitrary attributes with the `lz-genmove_analyze` specification.

## TODO

- Investigate compatibility with CGOS implementation.
  - [CGOS](https://github.com/zakki/cgos/tree/genmove_analyze) server
    - Minimal Python server implementation completed.
    - No Tcl/Tk viewer yet.
  - Async realtime notification seems to require many design changes.
- Investigate compatibility with NNGS implementation
