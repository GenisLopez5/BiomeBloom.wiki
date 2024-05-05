# BiomeBloom spec

## Protocol
Keep in mind that `int` means 64 bits!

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

- Dirt: Doesn't do anything
- Grass: 
    - If there's some `n` dirt adjacent to it, one of these `n` will randomly become grass
- Fire: 
    - Spreads to adjacent grass
    - If it's not adjacent to any grass, it dies out
- Water: 
    - Rolls down hill, following the height map
- Ant: 
    - Moves randomly to an adjacent dirt block
    - Dies if there's no adjacent dirt block




## Entity tags

| Numeric tag | Entity  |
|-------------|---------|
|           0 | Terra   |
|           1 | Herba   |
|           2 | Foc     |
|           3 | Aigua   |
|           4 | Formiga |


