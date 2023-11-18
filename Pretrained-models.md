Two types of pretrained models are needed for running EmotiVoice:
## The first type consists of TTS models that offer over 2000 voices.
You can obtain them by downloading [pretrained models](https://drive.google.com/drive/folders/1y6Xwj_GG9ulsAonca_unSGbJ4lxbNymM?usp=sharing).
Alternatively, I highly recommend using the following command to acquire them, which I highly recommend.

`git clone https://www.modelscope.cn/syq163/outputs.git`

Make sure to arrange the directory structure as follows:

<img width="261" alt="image" src="https://github.com/netease-youdao/EmotiVoice/assets/6308304/959e8e61-ca01-4db1-9f7d-44726f8f53d6">

If you encounter any difficulties, please refer to issue [#27](../issues/27) or [#21](../issues/21) for assistance.


## Another required pretrained model is 'simbert-base-chinese'.
You can obtain it using the following commands:
```sh
git lfs install
git lfs clone https://huggingface.co/WangZeJun/simbert-base-chinese WangZeJun/simbert-base-chinese
```

Alternatively, you can use the following command to get it:

`git clone https://www.modelscope.cn/syq163/WangZeJun.git`

If you encounter any difficulties, please refer to issue [#4](../issues/4) for assistance.