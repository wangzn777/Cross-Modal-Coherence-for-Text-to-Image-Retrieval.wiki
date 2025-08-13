## one-stage model:

### preprocess

```mermaid
graph TD
  image[image] --> image_encoder(Image Encoder)
  text[text] --> text_embed(Text Embed)
  image_encoder --> model[model]
  text_embed --> model
```

> prossible model reference:
>    1. xxxxx
>    2. xxxx
                       | - ...models? -> axiliary information(object, actions, scene, environment, etc.) -> congruence target label 


### congruence

```chart
image -> |image_encoder| \
                       | - discourse_classifier -> cogrent: {yes, no} -> BCEWithLogitsLoss + TripletLoss => loss
text ->  |text_encoder | /
```

### coherence

```chart
image -> |image_encoder| \
                       | - discourse_classifier -> cohrent: {r1, r2, r3, ...} -> BCEWithLogitsLoss + TripletLoss => loss
text ->  |text_encoder | /
```

calculate correlation special metrices

## two-stage model:

```
image -> |image_encoder| \
                       | - discourse_classifier -> cogrent: {yes, no}
text ->  |text_encoder | /             |
image -> |image_encoder| \            \|/
                       | -----------(concat)------------> CNN -> discourse_classifier -> cohrent: {r1, r2, r3, ...}
text ->  |text_encoder | /
```

1. image_encoder: resnet (替换为attention based model/visual transformer) + batch_norm + fc
1. text_encoder: sentence_encoder + batch_norm + fc
1. discourse_classifier: fc
1. sentence_encoder: embed_layer + lstm(替换替换为) [+ attention_layer]
1. attention_layer: hiden
1. CNN: representation model(feature extraction),找图片重要区域

