# Worksheet 13A

Media conversion outputs created with `ffmpeg`.

## Student Details
- **Name:** Venkata Vishaleswar Reddy Kandula
- **USN:** 2392608470
- **Institution:** Newton School of Technology (S-VYASA), Bangalore
- **GitHub:** [kvvishal7396](https://github.com/kvvishal7396)

## Files
| File | Description |
|---|---|
| `a.jpeg` | Source nature image |
| `Nature.mp4` | H.264 MP4 video converted from source `.mov` (`1280px` wide) |
| `b.gif` | Full-length GIF (`10 fps`, `480px` wide) |
| `b_short.gif` | Shorter 3-second GIF (`12 fps`, `480px` wide) |
| `b_smooth.gif` | Smooth 3-second palette-optimized GIF (`20 fps`, `480px` wide) |

## FFmpeg Commands Used
```bash
# Convert .mov to MP4
ffmpeg -i input.mov -vf "scale=1280:-2" -c:v libx264 -crf 24 -preset fast -an Nature.mp4

# Full GIF
ffmpeg -i Nature.mp4 -vf "fps=10,scale=480:-1:flags=lanczos" b.gif

# Short GIF (3s)
ffmpeg -t 3 -i Nature.mp4 -vf "fps=12,scale=480:-1:flags=lanczos" b_short.gif

# Smooth palette-optimized GIF (3s, 20fps)
ffmpeg -t 3 -i Nature.mp4 -vf "fps=20,scale=480:-1:flags=lanczos,split[s0][s1];[s0]palettegen[p];[s1][p]paletteuse" b_smooth.gif
```
