**OnPlayerUpdateCurtain:**
-----------------------------------

**Parameters:**
```
(
  playerid, // player id
  time, // time to open and close (ex.: time = 5000 | 2500 to open & 2500 to close)
  permanence, // How long will the curtain be closed
  curtainid, // id curtain, as if it were "dialogid"
  bool: invert, // controls "progress" (progress -- | progress ++)
  progress // progress of closing or opening
)
```

**Return Values:**
  - 1: The function executed successfully.

**Example Usage:**
```
public OnPlayerUpdateCurtain (playerid, time, permanence, curtainid, bool: invert, progress) {
  switch (progress) {
    case 125: { // {0, .., 255}
      SendCientMessage (playerid, -1, "125");
    }
  }
  return
    1
  ;
}
```

-----------------------------------
