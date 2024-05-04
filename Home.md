# BiomeBloom spec

## Protocol
Recordem que `int` vols dir 64 bits!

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
  int selected_tag;
  bool clicked;
};
```


## Rules

- Ant: If the pixel to its bottom is Nothing, walk to it
- TNT: If ant is neighbor, turn all of its neighbors and itself into Nothing 

## Entity tags

| Numeric tag | Entity  |
|-------------|---------|
|           0 | Nothing |
|           1 | Ant     |
|           2 | TNT     |
|           3 | Fire    |
|           4 | Water   |
|           5 | Lava    |
|           6 | Rock    |


## Color list
| Numeric tag | Color   |
|-------------|---------|
|           0 | Black   |
|           1 | TODO: Ant color |
|           2 | TNT     |
|           3 | Fire    |

## Bugs
` thread '<unnamed>' panicked at src/lib.rs:123:21:
index out of bounds: the len is 1200 but the index is 1203
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
fatal runtime error: failed to initiate panic, error 5
Aborted (core dumped)`