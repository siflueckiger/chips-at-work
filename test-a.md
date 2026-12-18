# Test A: Text und @diffs

### @diffs true

## Herz zeigen

Zieh den Block **zeige Symbol** in **beim Start**. Wähle das Herz.

```blocks
basic.showIcon(IconNames.Heart)
basic.forever(function () {
	
})
```

## Text anzeigen

Zieh den Block **zeige Text** unter das Herz.

```blocks
basic.showIcon(IconNames.Heart)
basic.showString("Hello!")
basic.forever(function () {
	
})
```

## Gesicht zeigen

Zieh noch einen Block **zeige Symbol** darunter. Wähle das fröhliche Gesicht.

```blocks
basic.showIcon(IconNames.Heart)
basic.showString("Hello!")
basic.showIcon(IconNames.Happy)
basic.forever(function () {
	
})
```
