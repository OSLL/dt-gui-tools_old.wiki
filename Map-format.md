# Layers format
## 0 - tile layer 
### Layer format
```yaml
### i/j - position in grid
### N/W/S/E - in tile kind
data:
- [asphalt, asphalt]
- [asphalt, asphalt]
- [straight/W, grass]
- [grass, grass]
tile_size: float
```

## 1 - traffic signs layer
### Layer format
```yaml
data:
- sign_type: str # stop/oneway-right/etc
  pos: [int, int, <slot>] or [float, float, float, float, float, float]
  tag_id: int # 1/6/etc
```

## 2 - ground apriltag layer
### Layer format
```yaml
data:
- tag_type: str # Localization/StreetName/etc
  pos: [int, int, <slot>] or [float, float, float, float, float, float]
  tag_id: int # 152/446/etc
```

## 3 - watchtower layer
### Layer format
```yaml
data:
- hostname: str # watchtower01
  pos: [???]
  camera_pose: [???]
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
- kind: str # duckie/bot. for duckiebot can use: duckiebot/DB18 to determine type of dB
  pose: [float,float,float]
  ID: int/str
  color: [int,int,int] or HEX-str
```

## 6 - decorations (i.e., static things)
```yaml
data:
- kind: str # house/tree/etc
  pos: [???]
  size: float
  mesh: [str, str]
```