# Layers format
## 0 - tile layer 
### Layer format
```yaml
data:
- pose: [int, int, int]
  angle: str # N,W,S,E
  type: str # A,B,C,D
tile_size: float
```

## 1 - traffic signs layer
### Layer format
```yaml
data:
- pose: [int, int, <slot>] or [float, float, float, float, float, float]
  tag_id: int # 1/6/etc
```

## 2 - ground apriltag layer
### Layer format
```yaml
data:
- pose: [int, int, <slot>] or [float, float, float, float, float, float]
  tag_id: int # 152/446/etc
```

## 3 - watchtower layer
### Layer format
```yaml
data:
- hostname: str # watchtower01
  pose: [float, float, float, float, float, float]
  camera_pose: [...]                                 # question about format/config
```

## 4 - regions layer
### Layer format
```yaml
data:
- tiles: 
    - [int, int]
    - [int, int]
  type: str # parking/neighborhood
```

## 5 - actors
### Layer format
```yaml
data:
- kind: str
  pose: [float, float, float, float, float, float]
  ID: int/str                           # question
  # color: [int,int,int] or HEX-str     # question: config?
```

## 6 - decorations (i.e., static things)
```yaml
data:
- kind: str # house/tree/etc
  pose: [float, float, float, float, float, float]
  size: float                           # question
  mesh: [str, str]                      # question
```