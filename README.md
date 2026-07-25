<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=000000&height=90&section=header" width="100%"/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com/?font=Special+Elite&size=32&pause=600&speed=25&color=FFFFFF&center=true&vCenter=true&width=520&height=55&lines=Keras+Neural+Network;&repeat=false">
  <img src="https://readme-typing-svg.demolab.com/?font=Special+Elite&size=32&pause=600&speed=25&color=000000&center=true&vCenter=true&width=520&height=55&lines=Keras+Neural+Network;&repeat=false" alt="name" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com/?font=Special+Elite&size=15&pause=700&speed=25&color=FFFFFF&center=true&vCenter=true&width=560&lines=Feedforward+net%2C+tuned+by+hand;Airbnb+superhost+prediction">
  <img src="https://readme-typing-svg.demolab.com/?font=Special+Elite&size=15&pause=700&speed=25&color=000000&center=true&vCenter=true&width=560&lines=Feedforward+net%2C+tuned+by+hand;Airbnb+superhost+prediction" alt="typing-svg" />
</picture>

⊹ ࣪ ˖

</div>

### What this is

A feedforward neural network built in Keras that predicts whether an Airbnb host will earn "superhost" status from listing data. This was an assignment for eCornell's Machine Learning Foundations course, but the point wasn't just getting the network to run, it was seeing how architecture and hyperparameter choices actually move the numbers.

Load the cleaned Airbnb dataset, build a multi-layer network with Keras, train it with SGD, then deliberately mess with the learning rate, epoch count, and layer count to see what helps and what hurts.

<div align="center">⊹ ˖ ° ⋆ ˖ ⊹</div>

### What I found tuning it

- **Learning rate 0.1 beat 0.5.** Bumping it up made training unstable and dropped accuracy from 80.8% to 78.3%.
- **Fewer epochs generalized better.** Cutting from 100 to 50 reduced overfitting and pulled test loss down from 0.645 to 0.444.
- **A smaller network won.** Dropping from three hidden layers (64, 32, 16) to two (64, 32) gave the best run overall: 84.2% accuracy, 0.397 test loss.

Bigger and longer-trained isn't automatically better, the smaller model trained for fewer epochs generalized the best of everything tried.

<div align="center">⊹ ˖ ° ⋆ ˖ ⊹</div>

### Tech Stack

![Python](https://img.shields.io/badge/python-000000?style=for-the-badge&logo=python&logoColor=white)
![Keras](https://img.shields.io/badge/keras-000000?style=for-the-badge&logo=keras&logoColor=white)
![TensorFlow](https://img.shields.io/badge/tensorflow-000000?style=for-the-badge&logo=tensorflow&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-000000?style=for-the-badge&logo=pandas&logoColor=white)
![scikit--learn](https://img.shields.io/badge/scikit--learn-000000?style=for-the-badge&logo=scikitlearn&logoColor=white)

<div align="center">⊹ ˖ ° ⋆ ˖ ⊹</div>

### How It Works

1. Load the Airbnb listings dataset and define the label: `host_is_superhost`
2. Convert boolean feature columns to floats, since Keras expects floating point input
3. Split into training and test sets
4. Build a `Sequential` model: input layer, hidden layers with ReLU activation, sigmoid output layer for binary classification
5. Compile with an SGD optimizer and binary cross-entropy loss
6. Train for a set number of epochs, logging progress every 5 epochs, with 20% of training data held out for validation
7. Evaluate on the test set and build a confusion matrix from the predictions
8. Re-run with different learning rates, epoch counts, and hidden layer configurations to compare results

<div align="center">⊹ ˖ ° ⋆ ˖ ⊹</div>

### Setup

```bash
git clone https://github.com/fang-evelyn/keras-neural-network.git
cd keras-neural-network
pip install -r requirements.txt
jupyter notebook
```

<div align="center">⊹ ˖ ° ⋆ ˖ ⊹</div>

### Next Steps

- Try an Adam optimizer alongside SGD to compare convergence speed
- Sweep hidden layer widths more systematically instead of trying configs one at a time
- Add early stopping instead of a fixed epoch count
