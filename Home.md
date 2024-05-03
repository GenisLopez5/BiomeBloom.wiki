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

- Sand: If there's an air/empty pixel below it, fall to it

## Entity tags

| Numeric tag | Entity  |
|-------------|---------|
|           0 | Nothing |
|           1 | Sand    |


## Color list
| Numeric tag | Color   |
|-------------|---------|
|           0 | Black   |
|           1 | TODO: Sand color |