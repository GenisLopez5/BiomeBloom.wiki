# BiomeBloom spec

## Protocol
Recordem que `int` vols dir 64 bits!!

- DAtom:
```C
struct DAtom {
    int material;
    bool obsolete;
};
```
- MouseInfo:
```C
struct MouseInfo {
  int posx;
  int posy;
  bool clicked;
};
```


## Rules

- Ant: If the pixel to its bottom is Nothing, walk to it

## Entity tags

| Numeric tag | Entity  |
|-------------|---------|
|           0 | Nothing |
|           1 | Ant    |


## Color list
| Numeric tag | Color   |
|-------------|---------|
|           0 | Black   |
|           1 | TODO: Ant color |