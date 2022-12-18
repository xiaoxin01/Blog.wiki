# Intermediate Machine Learning

## Pipeline

```python
# Preprocessing for numerical data
numerical_transformer = SimpleImputer(strategy='constant')

# Preprocessing for categorical data
categorical_transformer = Pipeline(steps=[
    ('imputer', SimpleImputer(strategy='most_frequent')),
    ('onehot', OneHotEncoder(handle_unknown='ignore'))
])

# Bundle preprocessing for numerical and categorical data
preprocessor = ColumnTransformer(
    transformers=[
        ('num', numerical_transformer, numerical_cols),
        ('cat', categorical_transformer, categorical_cols)
    ])

my_pipeline = Pipeline(steps=[('preprocessor', preprocessor),
                              ('model', model)
                             ])

# Preprocessing of training data, fit model 
my_pipeline.fit(X_train, y_train)
```

## Cross-Validation

因为数据集的随机性，所以一个模型可能在一部分验证集表现很好，但是在另外一部分验证集表现不好

使用 Cross-Validatiaon，比如将数据分为 5 份，进行 5 次实验，分别对这 5 份数据来计算 误差

### 什么时候使用？

* 对于小数据集，额外的计算负担不是什么大问题，您应该运行交叉验证。
* 对于更大的数据集，单个验证集就足够了。

```python
from sklearn.model_selection import cross_val_score

# Multiply by -1 since sklearn calculates *negative* MAE
scores = -1 * cross_val_score(my_pipeline, X, y,
                              cv=5,
                              scoring='neg_mean_absolute_error')

print("MAE scores:\n", scores)
```

## XGBost

梯度下降库

* early_stopping_rounds: 多少次没有下降之后，结束 cycle

```python
my_model = XGBRegressor(n_estimators=1000, learning_rate=0.05, n_jobs=4)
my_model.fit(X_train, y_train, 
             early_stopping_rounds=5, 
             eval_set=[(X_valid, y_valid)], 
             verbose=False)
```

## Data Leakage

### target leakage


### train-test contamination


# Computer Vision
Build convolutional neural networks with TensorFlow and Keras.

最擅长此任务的神经网络称为卷积神经网络（ convolutional neural networks）（有时我们会说 convnet 或 CNN。）卷积是赋予 convnet 各层独特结构的数学运算。 在以后的课程中，您将了解为什么这种结构在解决计算机视觉问题方面如此有效。

基用于从图像中提取特征。 它主要由执行卷积运算的层组成，但通常也包括其他类型的层。 （您将在下一课中了解这些内容。）

头部用于确定图像的类别。 它主要由致密层组成，但可能包括其他层，如 dropout。

## The Convolutional Classifier
Create your first computer vision model with Keras.

### Training the Classifier
训练期间网络的目标是学习两件事：

1. 从图像中提取哪些特征（base）
2. 哪个班级有什么特点（head）

如今，卷积神经网络很少从头开始训练。 更多时候，我们**重用预训练模型的基础**,然后，我们将一个**未经训练的 head** 连接到预训练的base。 换句话说，我们重用已经学会做的网络部分 1. 提取特征，并附加一些新的层来学习 2. Classify

重用预训练模型是一种称为**迁移学习**的技术。 它是如此有效，以至于现在几乎每个图像分类器都会使用它。

```python
# step 1, load data

# step 2, define pretrained base
pretrained_base = tf.keras.models.load_model(
    '../input/cv-course-models/cv-course-models/vgg16-pretrained-base',
)
pretrained_base.trainable = False

# step 3, attach head
from tensorflow import keras
from tensorflow.keras import layers

model = keras.Sequential([
    pretrained_base,
    # transforms the two dimensional outputs of the base into the one dimensional inputs needed by the head.
    layers.Flatten(),
    # head
    layers.Dense(6, activation='relu'),
    layers.Dense(1, activation='sigmoid'),
])

# step 4, train
# Since this is a two-class problem, we'll use the binary versions of crossentropy and accuracy
model.compile(
    optimizer='adam',
    loss='binary_crossentropy',
    metrics=['binary_accuracy'],
)

history = model.fit(
    ds_train,
    validation_data=ds_valid,
    epochs=30,
    verbose=0,
)
```

训练神经网络时，检查损失和度量图始终是个好主意。 历史对象在字典 history.history 中包含此信息。 我们可以使用 Pandas 将此字典转换为数据框并使用内置方法绘制它。

```python
import pandas as pd

history_frame = pd.DataFrame(history.history)
history_frame.loc[:, ['loss', 'val_loss']].plot()
history_frame.loc[:, ['binary_accuracy', 'val_binary_accuracy']].plot();
```

这是深度神经网络相对于传统机器学习模型的一大优势：给定正确的网络结构，深度神经网络可以学习如何设计解决问题所需的特征。

训练损失和验证损失保持相当接近的证据表明该模型不仅仅是记住训练数据，而是学习这两个类的一般属性。 但是，由于该模型在比 VGG16 模型更大的损失下收敛，它可能欠拟合一些，并且可以从一些额外的容量中获益。

## Convolution and ReLU
Discover how convnets create features with convolutional layers.

base 执行的特征提取包括三个基本操作：

1. 针对特定特征过滤图像（卷积）
2. 在过滤后的图像中检测该特征 (ReLU)
3. 压缩图像以增强特征（最大池化）

```python
from tensorflow import keras
from tensorflow.keras import layers

model = keras.Sequential([
    layers.Conv2D(filters=64, kernel_size=3, activation='relu'), # activation is None
    # More layers follow
])
```

convnet 在训练期间学习的权重主要包含在其卷积层中。 我们称这些权重为 kernel。 

使用 filters 参数，您可以告诉卷积层您希望它创建多少个特征映射作为输出。


### example

```python
# 1. filtering step
import tensorflow as tf

kernel = tf.constant([
    [-1, -1, -1],
    [-1,  8, -1],
    [-1, -1, -1],
])

plt.figure(figsize=(3, 3))
show_kernel(kernel)
```

```python
image_filter = tf.nn.conv2d(
    input=image,
    filters=kernel,
    # we'll talk about these two in lesson 4!
    strides=1,
    padding='SAME',
)

plt.figure(figsize=(6, 6))
plt.imshow(tf.squeeze(image_filter))
plt.axis('off')
plt.show();
```

```python
# 2. detection step
image_detect = tf.nn.relu(image_filter)

plt.figure(figsize=(6, 6))
plt.imshow(tf.squeeze(image_detect))
plt.axis('off')
plt.show();
```

现在我们已经创建了一个特征图！ 这些图像是 head 用来解决其分类问题的图像。 我们可以想象，某些特征可能更具有汽车的特征，而其他特征可能更具有卡车的特征。 训练期间卷积网络的任务是创建可以找到这些特征的 Kernal。

**the first two steps a convnet uses to perform feature extraction: filter with Conv2D layers and detect with relu activation.**

[这里](https://www.kaggle.com/code/jinxinc/exercise-convolution-and-relu/edit)有不少步骤(图片的变换)不知道在干嘛，以后再研究一下

最后有用 metrics 代替 image 来直观的展示 filter 和 detect 后的结果

## Maximum Pooling
Learn more about feature extraction with maximum pooling.

请注意，在应用 ReLU 函数（检测）后，特征图最终会出现大量“死区”，即仅包含 0 的大区域（图像中的黑色区域）。 在整个网络中携带这些 0 激活会增加模型的大小，且不会添加太多有用的信息。 我们希望压缩特征图以仅保留最有用的部分——特征本身。

这实际上就是最大池化的作用。 最大池化在原始特征图中获取激活补丁，并用该补丁中的最大激活替换它们。

```python
from tensorflow import keras
from tensorflow.keras import layers

model = keras.Sequential([
    layers.Conv2D(filters=64, kernel_size=3), # activation is None
    layers.MaxPool2D(pool_size=2),
    # More layers follow
])
```

```python
import tensorflow as tf

image_condense = tf.nn.pool(
    input=image_detect, # image in the Detect step above
    window_shape=(2, 2),
    pooling_type='MAX',
    # we'll see what these do in the next lesson!
    strides=(2, 2),
    padding='SAME',
)

plt.figure(figsize=(6, 6))
plt.imshow(tf.squeeze(image_condense))
plt.axis('off')
plt.show();
```
### Translation Invariance

当 MaxPool2D 移除其中一些像素时，它会移除特征图中的一些位置信息。 这为卷积网络提供了一种称为平移不变性的属性。 这意味着具有最大池化的卷积网络往往不会根据图像中的位置来区分特征。

这种对特征位置微小差异的不变性对于图像分类器来说是一个很好的特性。 仅仅因为视角或框架的不同，相同类型的特征可能位于原始图像的不同部分，但我们仍然希望分类器能够识别它们是相同的。 因为这种不变性内置于网络中，我们可以使用更少的数据进行训练：我们不再需要教它忽略这种差异。 这使卷积网络比只有密集层的网络具有更大的效率优势。

### Global Average Pooling

```python
model = keras.Sequential([
    pretrained_base,
    layers.GlobalAvgPool2D(),
    layers.Dense(1, activation='sigmoid'),
])
```

我们不再有 Flatten 层，它通常位于 base 之后，用于将 2D 特征数据转换为分类器所需的 1D 数据。 现在 GlobalAvgPool2D 层正在提供这个功能。 但是，它不是“取消堆叠”特征（如 Flatten），而是简单地用其平均值替换整个特征图。 虽然非常具有破坏性，但它通常工作得很好并且具有减少模型中参数数量的优势。

假设有 8 个 5x5 的 feature map，通过 global pooling 之后，变成了 (1, 8)，节省了 25 倍的 feature

通常，VGG16 会为每张图像生成 512 个特征图。 如果您愿意，GlobalAvgPool2D 层将这些中的每一个都减少到一个值，一个“平均像素”。

VGG16 基础生成 512 个特征图。 我们可以将每个特征图视为代表原始图像中的一些高级视觉特征——可能是轮子或窗户。 汇集一张地图给我们一个单一的数字，我们可以将其视为该特征的分数：如果该特征存在则大，如果不存在则小。 汽车往往在一组特征上得分高，而卡车在另一组特征上得分高。 现在，无需尝试将原始特征映射到类，head 只需处理 GlobalAvgPool2D 生成的这些分数，这是一个更容易解决的问题。

现代卷积网络中经常使用全局平均池化。 一个很大的优势是它大大减少了模型中的参数数量，同时仍然告诉您图像中是否存在某些特征——这对于分类通常是最重要的。 如果您正在创建一个卷积分类器，那么值得一试！

## The Sliding Window
Explore two important parameters: stride and padding.

strides 参数表示窗口在每一步应该移动多远，padding 参数描述我们如何处理输入边缘的像素。

```python
from tensorflow import keras
from tensorflow.keras import layers

model = keras.Sequential([
    layers.Conv2D(filters=64,
                  kernel_size=3,
                  strides=1,
                  padding='same',
                  activation='relu'),
    layers.MaxPool2D(pool_size=2,
                     strides=1,
                     padding='same')
    # More layers follow
])
```

每当任一方向的步幅大于 1 时，滑动窗口将在每一步跳过输入中的一些像素。

因为我们想要高质量的特征用于分类，所以卷积层的步幅通常为 (1, 1)。 增加步幅意味着我们在摘要中错过了潜在有价值的信息。 然而，最大池化层几乎总是具有大于 1 的步幅值，如 (2, 2) 或 (3, 3)，但不会大于窗口本身。

### Growing the Receptive Field

不太明白(输入输出)：https://www.kaggle.com/code/jinxinc/exercise-the-sliding-window/edit

也可以参考这篇：https://zhuanlan.zhihu.com/p/366184485

### One-Dimensional Convolution

```python
# kernel
detrend = tf.constant([-1, 1], dtype=tf.float32)
average = tf.constant([0.2, 0.2, 0.2, 0.2, 0.2], dtype=tf.float32)
spencer = tf.constant([-3, -6, -5, 3, 21, 46, 67, 74, 67, 46, 32, 3, -5, -6, -3], dtype=tf.float32) / 320
```

```python
# UNCOMMENT ONE
kernel = spencer
# kernel = average
# kernel = spencer

# Reformat for TensorFlow
ts_data = machinelearning.to_numpy()
ts_data = tf.expand_dims(ts_data, axis=0)
ts_data = tf.cast(ts_data, dtype=tf.float32)
kern = tf.reshape(kernel, shape=(*kernel.shape, 1, 1))

ts_filter = tf.nn.conv1d(
    input=ts_data,
    filters=kern,
    stride=1,
    padding='VALID',
)

# Format as Pandas Series
machinelearning_filtered = pd.Series(tf.squeeze(ts_filter).numpy())

machinelearning_filtered.plot();
```

## Custom Convnets
Design your own convnet.

```python
# step 1, load data

# step 2, define cnn
from tensorflow import keras
from tensorflow.keras import layers

model = keras.Sequential([

    # First Convolutional Block
    layers.Conv2D(filters=32, kernel_size=5, activation="relu", padding='same',
                  # give the input dimensions in the first layer
                  # [height, width, color channels(RGB)]
                  input_shape=[128, 128, 3]),
    layers.MaxPool2D(),

    # Second Convolutional Block
    layers.Conv2D(filters=64, kernel_size=3, activation="relu", padding='same'),
    layers.MaxPool2D(),

    # Third Convolutional Block
    layers.Conv2D(filters=128, kernel_size=3, activation="relu", padding='same'),
    layers.MaxPool2D(),

    # Classifier Head
    layers.Flatten(),
    layers.Dense(units=6, activation="relu"),
    layers.Dense(units=1, activation="sigmoid"),
])
model.summary()

# step 3, train
model.compile(
    optimizer=tf.keras.optimizers.Adam(epsilon=0.01),
    loss='binary_crossentropy',
    metrics=['binary_accuracy']
)

history = model.fit(
    ds_train,
    validation_data=ds_valid,
    epochs=40,
    verbose=0,
)
```

## Data Augmentation
Boost performance by creating extra training data.

提高机器学习模型性能的最佳方法是在更多数据上对其进行训练。 模型需要学习的示例越多，它就越能识别图像中哪些差异重要，哪些不重要。 更多数据有助于模型更好地泛化。

获取更多数据的一种简单方法是使用您已有的数据。 如果我们可以以保留类别的方式转换数据集中的图像，我们就可以教我们的分类器忽略这些类型的转换。 例如，照片中的汽车是朝左还是朝右都不会改变它是汽车而不是卡车的事实。 所以，如果我们用翻转的图像来增强我们的训练数据，我们的分类器就会知道“左或右”是它应该忽略的差异。

每次在训练期间使用图像时，都会应用新的随机变换。 这样，模型总是看到与以前看到的有些不同的东西。 训练数据中的这种额外差异有助于在新数据上建立模型。

重要的是要记住，并非每个转换都对给定的问题有用。 最重要的是，无论您使用什么转换，都不应该混淆这些类。 例如，如果您正在训练数字识别器，则旋转图像会混淆“9”和“6”。 最后，找到好的增强的最佳方法与大多数 ML 问题相同：试试看！

Keras 允许您以两种方式扩充数据。 第一种方法是将其包含在数据管道中，并使用类似 ImageDataGenerator 的函数。 第二种方法是使用 Keras 的预处理层将其包含在模型定义中。

```python
# step 1, load data
# step 2, Define model
from tensorflow import keras
from tensorflow.keras import layers
# these are a new feature in TF 2.2
from tensorflow.keras.layers.experimental import preprocessing


pretrained_base = tf.keras.models.load_model(
    '../input/cv-course-models/cv-course-models/vgg16-pretrained-base',
)
pretrained_base.trainable = False

model = keras.Sequential([
    # Preprocessing
    preprocessing.RandomFlip('horizontal'), # flip left-to-right
    preprocessing.RandomContrast(0.5), # contrast change by up to 50%
    # Base
    pretrained_base,
    # Head
    layers.Flatten(),
    layers.Dense(6, activation='relu'),
    layers.Dense(1, activation='sigmoid'),
])

# step 3, train and evaluate
model.compile(
    optimizer='adam',
    loss='binary_crossentropy',
    metrics=['binary_accuracy'],
)

history = model.fit(
    ds_train,
    validation_data=ds_valid,
    epochs=30,
    verbose=0,
)
```

模型的训练和验证曲线发散得相当快，表明它可以从一些正则化中获益。 该模型的学习曲线能够靠得更近，我们在验证损失和准确性方面取得了一些适度的改进。 这表明数据集确实从扩充中受益。

### preprocessing image

```python
# all of the "factor" parameters indicate a percent-change
augment = keras.Sequential([
    preprocessing.RandomContrast(factor=0.5),
    # preprocessing.RandomFlip(mode='horizontal'), # meaning, left-to-right
    # preprocessing.RandomFlip(mode='vertical'), # meaning, top-to-bottom
    # preprocessing.RandomWidth(factor=0.15), # horizontal stretch
    # preprocessing.RandomRotation(factor=0.20),
    preprocessing.RandomTranslation(height_factor=0.1, width_factor=0.1),
])


ex = next(iter(ds_train.unbatch().map(lambda x, y: x).batch(1)))

plt.figure(figsize=(10,10))
for i in range(16):
    image = augment(ex, training=True)
    plt.subplot(4, 4, i+1)
    plt.imshow(tf.squeeze(image))
    plt.axis('off')
plt.show()
```

数据增强是一种强大且常用的改进模型训练的工具，不仅适用于卷积网络，也适用于许多其他类型的神经网络模型。 无论您遇到什么问题，原则都是一样的：您可以通过添加“虚假”数据来弥补数据的不足。 试验增强是了解您的数据可以走多远的好方法！

