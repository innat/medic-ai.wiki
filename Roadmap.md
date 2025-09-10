# Currently 

- [x] **Tutorials**
   - [x] Covid-19 CT Scan Segmentation
   - [x] Covid-19 CT Scan Classification 
   - [x] BraTS (Brain Tumor Segmentation) 3D Segmentation
   - [x] BTCV Abdomen 3D Segmentation
   - [x] Spleen Segmentation 
- [ ] **Models**
   - [x] [UNETR](https://arxiv.org/abs/2103.10504)
   - [x] [SegFormer3D](https://github.com/OSUPCVLab/SegFormer3D)
   - [ ] [Primus](https://arxiv.org/html/2503.01835v1) [Code](https://github.com/MIC-DKFZ/dynamic-network-architectures/blob/main/dynamic_network_architectures/architectures/primus.py)
   - [ ] [nnFormer](https://github.com/282857341/nnFormer)
   - [x] [3D-TransUnet](https://github.com/Beckschen/3D-TransUNet)
   - [ ] [MediCLIP](https://github.com/cnulab/MediCLIP)
   - [ ] [VISTA](https://github.com/Project-MONAI/VISTA)
   - [ ] [MedSAM](https://github.com/bowang-lab/MedSAM) | [MedSAM-V2](https://github.com/bowang-lab/MedSAM2) | [SAM-Med-3D](https://github.com/uni-medical/SAM-Med3D)
   - [ ] 3D ImageNet (Classification + Segmentation-UNet)
      - [x] DenseNet
      - [ ] EfficientNet
      - [ ] ConvNeXt
      - [ ] SegResNet
      - [ ] ResNet-V2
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