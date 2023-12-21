**ShowPlayerCurtain:**
-----------------------------------

**Parameters:**
```
(
  playerid, // player id
  time, // time to open and close (ex.: time = 5000 | 2500 to open & 2500 to close)
  curtainid, // id curtain, as if it were "dialogid"
  permanence // How long will the curtain be closed
);
```

**Return Values:**
  - 1: The function executed successfully.
  - 0: The function failed to execute. The player is not connected, or a curtain already exists (IsCurtainExist).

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
```

-----------------------------------

