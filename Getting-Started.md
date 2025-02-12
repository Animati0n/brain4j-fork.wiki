## Getting Started with Brain4J

This guide will walk you through the basic features of **Brain4J**, from setting up your first model to making predictions.

---

### 🏗️ Creating Your First Model

Let's create a simple model to simulate the XOR operator.

### 1️⃣ Set Up Your Project
If you haven't checked it yet, follow the [Installation Guide](https://github.com/xEcho1337/brain4j/wiki/Installation).

### 2️⃣ Initialize a Model
Create a basic model using Brain4J:

```java
Model model = new Model(
        new DenseLayer(2, Activations.LINEAR), // 2 Input neurons
        new DenseLayer(32, Activations.MISH), // 32 Hidden neurons
        new DenseLayer(32, Activations.MISH), // 32 Hidden neurons
        new DenseLayer(1, Activations.SIGMOID) // 1 Output neuron for classification
);

model.compile(WeightInit.HE, LossFunctions.BINARY_CROSS_ENTROPY, new Adam(0.1), new StochasticUpdater());
```

### 3️⃣ Train the Model

After, we need a data set to train the model on.

```java
DataSet dataSet = new DataSet();

for (int x = 0; x < 2; x++) {
    for (int y = 0; y < 2; y++) {
        int output = x ^ y;

        dataSet.add(Vector.of(x, y), Vector.of(output));
    }
}

// Fit the model for 1000 epoches
for (int i = 0; i < 1000; i++) {
    model.fit(dataSet);
}
```

###  4️⃣ Make Predictions and Evaluation

Once trained, you can use the model to make predictions.

```java
for (DataRow row : dataSet) {
    Vector prediction = model.predict(row.inputs());

    System.out.println("Expected: " + row.outputs() + " -> Predicted: " + prediction);
}

// You can also evaluate the accuracy using the evaluate method
double loss = model.evaluate(dataSet);
System.out.println("Loss: " + loss);
```

### 📚 Next Steps

- Explore Features: Check out [Advanced Usage](https://github.com/xEcho1337/brain4j/wiki/Advanced-Usage).