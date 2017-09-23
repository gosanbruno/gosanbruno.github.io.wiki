Use imagemagick to create a tiled pattern, with the images offset slightly to produce a diagonal pattern. 

```
convert -colors 32 -extent 600x600 -background none ramen.svg ramen.png

infile="ramen.png"

h2=`convert $infile -format "%[fx:round(h/2)]" info:`

convert $infile \( -clone 0 -roll +0+$h2 \) +append -write mpr:mytile +delete -size 6000x6000 tile:mpr:mytile -density 300 tile_ramen.png
```