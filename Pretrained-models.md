Two types of Pretrained models are required to run EmotiVoice:
## One is TTS Models providing more than 2000 voices.
You can download it from [pretrained models](https://drive.google.com/drive/folders/1y6Xwj_GG9ulsAonca_unSGbJ4lxbNymM?usp=sharing).
Alternatively, you can use the following command to get it: `git clone https://www.modelscope.cn/syq163/outputs.git`, which I highly recommend.
The directory structure should be as follows:

<img width="261" alt="image" src="https://github.com/netease-youdao/EmotiVoice/assets/6308304/959e8e61-ca01-4db1-9f7d-44726f8f53d6">

If you have problems, please take a look at issue [#27](../issues/27) or [#27](../issues/21).


## Another one is the 'simbert-base-chinese'
You can use the following command to get it
```sh
git lfs install
git lfs clone https://huggingface.co/WangZeJun/simbert-base-chinese WangZeJun/simbert-base-chinese
```

Alternatively, you can use the following command to get it:
`git clone https://www.modelscope.cn/syq163/WangZeJun.git`

If you have problems, please take a look at issue [#4](../issues/4).