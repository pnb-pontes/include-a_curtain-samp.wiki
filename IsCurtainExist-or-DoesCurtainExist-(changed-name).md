**IsCurtainExist** or **DoesCurtainExist:**
-----------------------------------

**Parameters:**
```
(
  playerid, // player id
);
```

**Return Values:**
  - true: Curtain exists.
  - false: The curtain does not exist, the textdraw is not created.

**Example Usage:**
```
enum {
  CURTAIN_EX
};

public OnPlayerConnect (playerid) {
  if (!IsCurtainExist (playerid))
    ShowPlayerCurtain (playerid, ((1000 * 2) * 2), CURTAIN_EX, (1000 * 2));
  return
    1
  ;
}
```
-------------------------------------------------
