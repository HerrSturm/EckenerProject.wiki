Hier die Dokumentation der Methoden und der Konstruktoren der Klassen notieren.

# Charakter

# Block
Mit `import blockClass` importieren /n
`blockClass.block(size, position, color)`
    **size**     = Tupel aus Länge und Höhe (in Blockgröße(24x24) =>Eingabe:(1,1))
    **position** = Tupel aus x-,y-Koordinate (in Blockgröße (24x24) =>Eingabe:(1,1)) 
    **color**    = vorher definierte Farbe in RGB 
Beispiel: 
`brown = (150,80,50)`
`b1 = blockClass.block((10, 10), (0,26), brown)`
Kreiert braunes Rechteck aus 10 Blocklängen(10*24px) und 10 Blockhöhen(10*24px) beim 0. x-Block (x=0*24px) und beim 26. y-Block (y=26*24px).

Methoden:
    `update():`
        zeichnet den Block neu
    `move(position):`
        bewegt den block um die eingegebenen Parameter PIXEL FÜR PIXEL
        Beispiel: 
        `b1.blockClass.move(1,2)` -> Bewegt b1 um 1 Pixel nach rechts und 2 Pixel nach oben


# Hitbox

# Vec2

# Layer
