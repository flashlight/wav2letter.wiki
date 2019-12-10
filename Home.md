## Overview

wav2letter++ is a fast, open source speech processing toolkit from the Speech team at Facebook AI Research built to facilitate research in end-to-end models for speech recognition. It is written entirely in C++ and uses the [ArrayFire](https://github.com/arrayfire/arrayfire) tensor library and the [flashlight](https://github.com/facebookresearch/flashlight) machine learning library for maximum efficiency. Our approach is detailed in this [arXiv paper](https://arxiv.org/abs/1812.07625).

To start with wav2letter please have a look at wiki:
- [Installation](https://github.com/facebookresearch/wav2letter/wiki/Installation-(Building)-wav2letter--)
- [Data Preparation](https://github.com/facebookresearch/wav2letter/wiki/How-to-prepare-the-data%3F)
- [Training](https://github.com/facebookresearch/wav2letter/wiki/Train-a-model)
- [Testing / Beam Search Decoding](https://github.com/facebookresearch/wav2letter/wiki/Decoder-wiki)

To get started with wav2letter++, checkout the [tutorials](https://github.com/facebookresearch/wav2letter/tree/master/tutorials) section.

We also provide complete recipes for WSJ, Timit and Librispeech for previously published papers: data preparation step and models training/decoding recipes along with the pre-trained models. All of them can be found in [recipes](https://github.com/facebookresearch/wav2letter/tree/master/recipes) folder.

Finally, we provide [Python bindings](bindings/python) for a subset of wav2letter++ (featurization, beam search decoder, and ASG criterion).

## Citation

If you use the code in your paper, then please cite it as:

```
@article{pratap2018w2l,
  author          = {Vineel Pratap, Awni Hannun, Qiantong Xu, Jeff Cai, Jacob Kahn, Gabriel Synnaeve, Vitaliy Liptchinsky, Ronan Collobert},
  title           = {wav2letter++: The Fastest Open-source Speech Recognition System},
  journal         = {CoRR},
  volume          = {abs/1812.07625},
  year            = {2018},
  url             = {https://arxiv.org/abs/1812.07625},
}
```

## Join the wav2letter community
* Facebook page: https://www.facebook.com/groups/717232008481207/
* Google group: https://groups.google.com/forum/#!forum/wav2letter-users
* Contact: vineelkpratap@fb.com, awni@fb.com, qiantong@fb.com, jcai@fb.com, jacobkahn@fb.com, gab@fb.com, vitaliy888@fb.com, locronan@fb.com

See the [CONTRIBUTING](CONTRIBUTING.md) file for how to help out.

## License
wav2letter++ is BSD-licensed, as found in the [LICENSE](LICENSE) file.