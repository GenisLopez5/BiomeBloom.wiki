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

- Terra no fa res
- Herba: 
    - si toca terra la terra passa a ser Herba
- Foc: 
    - si toca herba (no en diagonal) la xafa
    - si al voltant (no en diagonal) no te cap herba es mor (es torna terra)
- Aigua: 
    - baixa
- Formiga: 
    - es mou cap a una terra contigua
    - si no hi ha terra al voltant mor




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
|           7 | XXXX    |
|           8 | XXXX    |
|           9 | Burnt   |


## Color list
| Numeric tag | Color   |
|-------------|---------|
|           0 | Black   |
|           1 | TODO: Ant color |
|           2 | TNT     |
|           3 | Fire    |

