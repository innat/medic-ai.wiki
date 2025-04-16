## Backend Compatibility
- [x] TensorFlow backend support.
- [x] Torch backend support.
- [x] Jax backend support.

## Device Compatibility
- [x] Multi-GPU support.
- [ ] TPU-V3 support.

# Currently 

- [ ] **Tutorials**
   - [x] Covid-19 CT Scan Segmentation
   - [x] Covid-19 CT Scan Classification 
   - [ ] BraTS 3D Segmentation
   - [ ] BTCV Abdomen 3D Segmentation


# 2025.04.15
- [x] **Callback**
    - [x] `SlidingWindowInferenceCallback`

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