# BiomeBloom spec

## Protocol
- DAtom:
```rs
[repr(C)]
pub struct DAtom {
    material: u64,
    obsolete: bool,
}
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