**HidePlayerCurtain:** (new)
-----------------------------------

**Parameters:**
```
(
  playerid // player id
);
```

**Return Values:**
  - 1: The function executed successfully.
  - 0: The function failed to execute. The curtain doesn't exist (ShowPlayerCurtain).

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
      HidePlayerCurtain (playerid);
    }
  }
  return
    1
  ;
}

```

-----------------------------------
