# Currently 

- [x] **Tutorials**
   - [x] Covid-19 CT Scan Segmentation
   - [x] Covid-19 CT Scan Classification 
   - [x] BraTS (Brain Tumor Segmentation) 3D Segmentation
   - [x] BTCV Abdomen 3D Segmentation
   - [x] Spleen 3D Segmentation 
   - [x] ISIC-2017 2D Lesion Segmentation
   - [x] MedMNIST 2D Classification
- [ ] **AutoML**
   - [ ] [nnUNet](https://github.com/mic-dkfz/nnunet) [nnUNet-tf](https://github.com/NVIDIA/DeepLearningExamples/blob/master/TensorFlow2/Segmentation/nnUNet/README.md) [DynUNet](github.com/Project-MONAI/tutorials/tree/main/modules/dynunet_pipeline)
- [ ] **VQA Models**
   - [LLaVA-Med](https://github.com/microsoft/LLaVA-Med)
   - [ ] [VISTA](https://github.com/Project-MONAI/VISTA)
   - [ ] [MedSAM](https://github.com/bowang-lab/MedSAM) | [MedSAM-V2](https://github.com/bowang-lab/MedSAM2) | [SAM-Med-3D](https://github.com/uni-medical/SAM-Med3D) | [SAM-Med2D](https://github.com/OpenGVLab/SAM-Med2D)
   - [meditron](https://github.com/epfLLM/meditron)
   - [medAlpaca](https://github.com/kbressem/medAlpaca)
   - [visual-med-alpaca](https://github.com/cambridgeltl/visual-med-alpaca)
   - [MedRAX](https://github.com/bowang-lab/MedRAX)
- [ ] **Models**
   - [x] [UNETR](https://arxiv.org/abs/2103.10504)
   - [x] [UNETR++](https://github.com/Amshaker/unetr_plus_plus)
   - [x] [SegFormer3D](https://github.com/OSUPCVLab/SegFormer3D)
   - [x] [Attention-UNet](https://arxiv.org/abs/1804.03999)
   - [x] UNet++ ([XNet](https://arxiv.org/abs/1807.10165))
   - [ ] [XNet](https://github.com/Yanfeng-Zhou/XNet)
   - [ ] [3DUX-Net](https://github.com/MASILab/3DUX-Net)
   - [ ] [DeformUX-Net](https://github.com/MASILab/deform-uxnet)
   - [ ] [CSPNet](https://arxiv.org/abs/1911.11929)
   - [ ] [SwinUNet](https://github.com/innat/medic-ai/issues/14)
   - [ ] [SwinMM](https://github.com/UCSC-VLAA/SwinMM/tree/master)
   - [ ] [Primus](https://arxiv.org/html/2503.01835v1) [Code](https://github.com/MIC-DKFZ/dynamic-network-architectures/blob/main/dynamic_network_architectures/architectures/primus.py)
   - [ ] [nnFormer](https://github.com/282857341/nnFormer)
   - [ ] [mamba](https://github.com/state-spaces/mamba)
   - [ ] [U-Mamba](https://github.com/bowang-lab/U-Mamba)
   - [ ] [MedNeXt](https://github.com/MIC-DKFZ/MedNeXt)
   - [x] [3D-TransUnet](https://github.com/Beckschen/3D-TransUNet)
   - [ ] [MediCLIP](https://github.com/cnulab/MediCLIP)
   - [ ] [TransBTS](https://github.com/Rubics-Xuan/TransBTS)
   - [ ] [TransFuse](https://arxiv.org/abs/2102.08005) [Code](https://github.com/Rayicer/TransFuse)
   - [ ] [UTNet](https://github.com/yhygao/UTNet)
   - [ ] [MedFormer (aka UTNet V2)](https://github.com/yhygao/CBIM-Medical-Image-Segmentation)
   - [ ] [Universal Medical Image Segmentation](https://github.com/yhygao/universal-medical-image-segmentation)
   - [x] 3D ImageNet (Classification + Segmentation-UNet)
      - [x] DenseNet
      - [x] EfficientNet V1 and V2
      - [x] ConvNeXt V1 and V2
      - [x] SE-ResNeXt, ~SE-Net~, SE-ResNet, ResNeXt
      - [x] ResNet-V1 and V2
      - [x] Xception
- [ ] **Utility**
   - [ ] [MASI](https://arxiv.org/html/2409.11169v1)
   - [ ] [Gradient Checkpointing](https://keras.io/api/rematerialization/)
   - [ ] Sliding Window Inference for ONNX runtime


## Backend Compatibility
- [x] TensorFlow backend support.
- [x] Torch backend support.
- [x] Jax backend support.

## Device Compatibility
- [x] Multi-GPU support.
- [x] TPU-V3 support.

# 2026.01.20
The following features are added
- [x] **RandCutOut** transformation
- [x] **RandSpatialCrop** transformation with ignore label aware
- [x] **clDice** loss for airway or centerline segmentation
- [x] **UNETR++** models.

# 2025.10.25
The following models are included.
- [x] **DeepLabV3Plus**
- [x] **UNet++**
- [x] **Swin Transformer V2**
- [x] **SE-ResNet**
- [x] **ResNeXt**
- [x] **SE-ResNeXt**
- [x] **ConvNeXt**
- [x] **Xception**

The following layers are included.
- [x] **SeparableConv3D**
- [x] **DepthwiseConv3D**
- [x] **ResizingND**

The following utilies are included.
- [x] **ModelRegistry**
- [x] **DescribeMixin**

# 2025.09.12
The following models are included. They all support 2D and 3D inputs and tested on Multi-GPU as well as TPU-VM.
- [x] **SwinUNETR**
- [x] **UNETR**
- [x] **ViT**
- [x] **TransUNet**
- [x] **SegFormer**

# 2025.04.15
- [x] **Callback**
    - [x] `SlidingWindowInferenceCallback`
- [x] **Inference**
    - [x] `SlidingWindowInference`

# 2025.03.20
- [x] **Model**
    - [x] `Swin Transformer`: 3D Classification Model.
- [x] **Transformation**
    - [x] `RandRotate90`
    - [x] `RandSpatialCrop`
    - [x] `Resize`
    - [x] `RandShiftIntensity`
    - [x] `NormalizeIntensity`
    - [x] `TensorBundle`
- [x] **Metrics**
    - [x] `SparseDiceMetric`
- [x] **Losses**
    - [x] `BinaryDiceCELoss`
    - [x] `CategoricalDiceCELoss`
    - [x] `SparseDiceCELoss`
    - [x] `SparseDiceLoss`

# 2025.02.25

- [x] **Model**
    - [x] `SwinUNETR`: 3D Segmentation Model.
- [x] **Transformation**
    - [x] `RandCropByPosNegLabel`
    - [x] `CropForeground`
    - [x] `Spacing`
    - [x] `SignalFillEmpty`
    - [x] `Orientation`
    - [x] `RandFlip`
- [x] **Metrics**
    - [x] `BinaryDiceMetric`
    - [x] `CategoricalDiceMetric`
- [x] **Losses**
    - [x] `BinaryDiceLoss`
    - [x] `CategoricalDiceLoss`