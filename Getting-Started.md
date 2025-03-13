This guide will walk you through the basic features of **Brain4J**, from setting up your first model to making predictions.

## 🏗️ Creating Your First Model
Let's create a simple model to simulate the XOR operator.

### 1️⃣ Set Up Your Project
If you haven't checked it yet, follow the [Installation Guide](https://github.com/xEcho1337/brain4j/wiki/Installation).

### 2️⃣ Initialize a Model
Create a basic model using Brain4J:

```java
Sequentialmodel = new Sequential(
        new DenseLayer(2, Activations.LINEAR), // 2 Input neurons
        new DenseLayer(32, Activations.MISH), // 32 Hidden neurons
        new DenseLayer(32, Activations.MISH), // 32 Hidden neurons
        new DenseLayer(1, Activations.SIGMOID) // 1 Output neuron for classification
);

model.compile(LossFunctions.BINARY_CROSS_ENTROPY, new Adam(0.1));
```

### 3️⃣ Train the Model
To train the model we need some data, for the XOR we can generate it:

```java
DataSet<DataRow> dataSet = new DataSet<>();

for (int x = 0; x < 2; x++) {
    for (int y = 0; y < 2; y++) {
        int output = x ^ y;

        dataSet.add(new DataRow(Vector.of(x, y), Vector.of(output)));
    }
}

// Fit the model for 1000 epoches
model.fit(dataSet, 1000);
```

### 4️⃣ Make Predictions and Evaluation
Once trained, you can use the model to make predictions.

```java
// You can evaluate the model like this
EvaluationResult evaluation = model.evaluate(dataSet);
double loss = model.loss(dataSet);

System.out.println("Loss: " + loss);
System.out.println(evaluation.confusionMatrix());
```

## 📚 Next Steps

- Explore Features: Check out [[Advanced Usage]]