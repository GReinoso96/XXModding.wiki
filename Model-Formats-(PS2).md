The model format is a hierarchy/tree structure, the actual model file is contained in _amh.bin files, which are simple containers that pack the model and its skeleton.

Models are Y-Up.

## Block Format
```
u32 type
u32 object_count
u32 total_size
```

## Block Structure (Type)
```
Container (0x1)
├Header (0x20000)
├Models (0x2)
│└Objects (0x4) 8
│ ├Faces (0x5)
│ │└Face Strips (0x30000 or 0x40000)
│ ├Material Remap (0x50000)
│ ├Material Indexes (0x60000)
│ ├Vertex Buffer (0x70000)
│ ├Vertex Normals (0x80000)
│ ├Vertex UVs (0xA0000)
│ ├Vertex Colors (0xB0000)
│ ├Vertex Weights (0xC0000)
│ └Render Flags (0xF0000)
├Materials (0x9)
│ └Material (0x1-0x5)
└Textures (0xA)
  └Texture (0x0)
```

### Vertex Buffer
```
vec3[count] xyz
```

### Face Strips
```
for n in count:
    u16 vert_cnt
    u16 unk
    for x in vert_cnt:
        u32 vertex_id
```