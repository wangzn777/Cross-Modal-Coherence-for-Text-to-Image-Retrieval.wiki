## one stage model:

### preprocess

```chart
image -> |image_encoder| \
                       | - discourse_classifier -> axilaury information(object, actions, scene, environment, etc.) -> BCEWithLogitsLoss + TripletLoss => loss
text ->  |text_encoder | /
```

### congrent

```chart
image -> |image_encoder| \
                       | - discourse_classifier -> cogrent: {yes, no} -> BCEWithLogitsLoss + TripletLoss => loss
text ->  |text_encoder | /
```

### conhrent

```chart
image -> |image_encoder| \
                       | - discourse_classifier -> cohrent: {r1, r2, r3, ...} -> BCEWithLogitsLoss + TripletLoss => loss
text ->  |text_encoder | /
```

calculate correlation special metrices

## two stage model:

```
image -> |image_encoder| \
                       | - discourse_classifier -> cogrent: {yes, no}
text ->  |text_encoder | /             |
image -> |image_encoder| \            \|/
                       | -----------(concat)------------> discourse_classifier -> cohrent: {r1, r2, r3, ...}
text ->  |text_encoder | /
```

1. image_encoder: resnet (替换为attention based model/visual transformer) + batch_norm + fc
1. text_encoder: sentence_encoder + batch_norm + fc
1. discourse_classifier: fc
1. sentence_encoder: embed_layer + lstm(替换替换为) [+ attention_layer]
1. attention_layer: hiden

