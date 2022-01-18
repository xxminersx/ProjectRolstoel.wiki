## Data verwerken
**Code die word gebruikt om tags te updaten met de JSON data**
**TagManager.java**

```java
public void updateTags(JsonElement array){
        array.getAsJsonArray().forEach(jsonElement -> {

        JsonObject object = jsonElement.getAsJsonObject();

        String TagId = getTagID(object.get("tagId").getAsInt());

        if (object.get("success").getAsBoolean()){

        Optional<Tag> optionalTag = getTagById(TagId);


        if (optionalTag.isPresent()){

            Tag tag = optionalTag.get();

            if (object.get("data") == null) return;

            JsonObject data = object.get("data").getAsJsonObject();

            if (data == null) return;

            JsonObject coordinates = data.get("coordinates").getAsJsonObject();

            if (coordinates == null) return;


            int x = coordinates.get("x").getAsInt();
            int y = coordinates.get("y").getAsInt();


            tag.setX(x);
            tag.setY(y);


            Optional<Region> optionalRegion = Main.regionManager.getRegionFromTag(tag);
            if (optionalRegion.isPresent()) {
                tag.setLocatie(optionalRegion.get().getName());
            }else {
                tag.setLocatie("geen");
            }

        } else {
            Tag tag = new Tag(TagId);
            tags.add(tag);
        }
            }
        });

    }
```

## Voorbeeld data
```json
[
  {
	"version": "2.0",
    "tagId": "7057",
    "timestamp": 1615930183.68305,
    "data": {
      "metrics": {
        "latency": 24,
        "rates": {
          "success": 1.75,
          "update": 1.75,
          "packetLoss": 0.04
        }
      },
      "tagData": {
        "blinkIndex": 51718,
        "status": "2",
        "events": [
          {
            "type": 1,
            "timestamp": 1615930179.1052644
          },
          {
            "type": 0,
            "timestamp": 1615930179.827918
          },
          {
            "type": 0,
            "timestamp": 1615930180.628115
          }
        ],
        "accelerometer": [
          [
            515,
            -42,
            -882
          ],
          [
            347,
            -27,
            -792
          ],
          [
            27,
            0,
            -710
          ],
          [
            82,
            -7,
            -589
          ],
          [
            -113,
            31,
            -953
          ],
          [
            -15,
            -19,
            -1007
          ]
        ]
      },
      "anchorData": [
        {
          "tagId": "7057",
          "anchorId": "22367",
          "rss": -120
        },
        {
          "tagId": "7057",
          "anchorId": "28205",
          "rss": -82.36
        },
        {
          "tagId": "7057",
          "anchorId": "3265",
          "rss": -85.53
        },
        {
          "tagId": "7057",
          "anchorId": "46990",
          "rss": -80.82
        },
        {
          "tagId": "7057",
          "anchorId": "17417",
          "rss": -88.05
        },
        {
          "tagId": "7057",
          "anchorId": "50602",
          "rss": -88.05
        }
      ],
      "coordinates": {
        "x": 1148,
        "y": 25191,
        "z": 350
      },
      "score": 0.25350121652747626,
      "type": 1,
    },
    "success": true
  }
]
```



