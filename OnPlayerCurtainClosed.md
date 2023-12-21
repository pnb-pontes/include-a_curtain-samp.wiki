**OnPlayerCurtainClosed:**
-----------------------------------

**Parameters:**
```
(
  playerid, // player id
  curtainid, // id curtain, as if it were "dialogid"
)
```

**Return Values:**
  - 1: The function executed successfully.

**Example Usage:**
```
enum {
  CURTAIN_EX
};

public OnPlayerConnect (playerid) {
  ShowPlayerCurtain (playerid, ((1000 * 2) * 2), CURTAIN_EX, (1000 * 2));
  return
    1
  ;
}

public OnPlayerCurtainClosed (playerid, curtainid) {
  switch (curtainid) {
    case CURTAIN_EX: {
      SendCientMessage (playerid, -1, "Execute CURTAIN_EX");
    }
  }
  return
    1
  ;
}
```

-------------------------------------------------
