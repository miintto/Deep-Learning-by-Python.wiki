SGD를 이용해서 학습시켰고 epoch는 5번만 이용해 학습시켰다.

~~~python
>>> fig, ax = plt.subplots(2, 1)

>>> ax[0].set_yticklabels('Loss')
>>> ax[0].plot(hist.history['loss'])
>>> ax[0].plot(hist.history['val_loss'])
>>> ax[0].legend(['Training', 'Validation'])

>>> ax[1].set_xticklabels('Epochs')
>>> ax[1].set_yticklabels('Accuracy')
>>> ax[1].plot(hist.history['acc'])
>>> ax[1].plot(hist.history['val_acc'])
>>> ax[1].legend(['Training', 'Validation'])
~~~
<img src="https://raw.githubusercontent.com/miintto/Deep-Learning-by-Python/master/img/CNN_Image_1.png">
