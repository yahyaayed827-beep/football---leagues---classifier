# Football Leagues Logo Classifier

An image classification model that recognizes football club logos
and predicts which league they belong to.

## Idea
The model looks at a club logo and classifies it into one of 6 leagues:
[Premier League,Egyptian Premier League,LaLiga,Bundesliga,Serie A,Ligue 1]
## How it was built
- Tool: Google Teachable Machine (Image Project)
- Classes: 6 (one per league)
- Training images: about [3:5] images per class
- Exported as TensorFlow.js

## Results
- Works well on: [ Premier League and La Liga logos]
- Struggles with: [logos with similar colors]
- Unseen clubs: [There are some obstacles that I face due to the size of the data]


## What I learned
- More varied images give better accuracy.
- The model memorizes logo shapes instead of understanding leagues.

## Files
- `model.json`: model structure
- `metadata.json`: class labels
- `weights.bin`: trained weights

## Try it
[https://teachablemachine.withgoogle.com/models/IfGVIpeGz/]
