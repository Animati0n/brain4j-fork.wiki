## Getting Started with Brain4J

This guide will walk you through the basic features of **Brain4J**, from setting up your first model to making predictions.

### 📌 Prerequisites

Before you begin, make sure you have:

- **A brain**
. **Brain4J installedù**
- **A basic understanding of Java**

---

### 🏗️ Creating Your First Model

Let's create a simple Brain4J model and train it with sample data.

### 1️⃣ **Set Up Your Project**
If you haven't checked it yet, follow the [Installation Guide](https://github.com/xEcho1337/brain4j/wiki/Installation).

### 2️⃣ **Initialize a Model**
Create a basic model using Brain4J:

```java
private Model getModel() {
    Model model = new Model(
            new DenseLayer(2, Activations.LINEAR), // 2 Input neurons
            new DenseLayer(32, Activations.MISH), // 32 Hidden neurons
            new DenseLayer(32, Activations.MISH), // 32 Hidden neurons
            new DenseLayer(1, Activations.SIGMOID) // 1 Output neuron for classification
    );

    return model.compile(WeightInit.HE, LossFunctions.BINARY_CROSS_ENTROPY, new Adam(0.1), new StochasticUpdater());
}
```

TO FINISH