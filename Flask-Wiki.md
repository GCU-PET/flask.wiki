# YoloV8
### Data & Labelling

<img src="https://github.com/GCU-PET/PET_wiki/assets/112566149/8478e675-c373-4311-9fa2-63d5e5fd260b" width="400px" height="auto" />

We downloaded the dataset from AI HUB.
These data were extracted as txt files in the form of yolo using Python code with bounding boxes and class labelled json files.
CAT numbered each posture from 0 to 11, DOG numbered each posture from 12 to 25. YOLO learned 12 and 13 postures, respectively.

> epoch=100
<img src="https://github.com/GCU-PET/PET_wiki/assets/112566149/4dc7e8b0-a5c5-4af5-9bb3-4f44c1b650fc" width="400px" height="auto" />

This is the result of learning with epoch=100 with the Yolo8n model. The accuracy was not good.

> epoch=300
<img src="https://github.com/GCU-PET/PET_wiki/assets/112566149/69ab397c-776d-48f7-a4e3-9d447881a41f" width="400px" height="auto" />

This is the result of learning with epoch=300 with the Yolo8m model. We confirmed that it looked relatively better than the previous results.

### Predict

<img src="https://github.com/GCU-PET/PET_wiki/assets/112566149/83edfd9c-f37c-48f0-854a-ee307fc1562b" width="400px" height="auto" />

The prediction using the learned YOLO model can be done on the flask server.
If the node server sends the webcam's image file every second, the flask server predicts the posture of the image and hands the predicted value back to the node.

<img src="https://github.com/GCU-PET/PET_wiki/assets/112566149/c4731534-e81b-4d32-9145-fedb1e6ec7f7" width="400px" height="auto" />