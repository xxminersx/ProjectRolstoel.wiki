
## Gebruik in code

Maak een nieuwe regio / lokaal:

X*/Y* Is de hoek van het lokaal, coordinaten gekregen uit de data van Pozyx
**RegionManager.java**
```java
Region region = new Region("naam", x1, x2, y1, y2);
Main.regionManager.registerRegion(region);
```

## Functies

```java
public boolean isTagInRegion(Tag tag){
    long x = tag.getX();
    long y = tag.getY();
    return x > x1 && x < x2 && y > y1 && y < y2;
}
```