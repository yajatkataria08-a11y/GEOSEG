# 🛰️ GeoSeg: The Master Encyclopedia, Research Alignment & Infographic Compendium
### Multispectral Land Cover Segmentation and Progressive Super-Resolution of Satellite Images in a Single Geospatial Platform

> **Authors:** Yajat Kataria, Anushka Mathur  
> **Contributors:** Gaurav Jain, Tanisha, Sanidhya Wabhitkar  
> **Faculty Guide:** Dr. Rajneesh Kumar Patel (Assistant Professor, School of Computing Science and Engineering, VIT Bhopal University, Kothrikalan, Sehore, Madhya Pradesh 466114, India)  
> **Repository:** <https://github.com/yajatkataria08-a11y/GEOSEG>  
> **Primary Research Alignment:** *GeoSeg: Multispectral Land Cover Segmentation and Progressive Super-Resolution of Satellite Images in a Single Geospatial Platform* (`GeoSeg_Research_Paper (4).docx`)

<p align="center">
  <img src="asset/guide/system_architecture_infographic.svg" width="100%" alt="GeoSeg End-to-End System Architecture Infographic" />
</p>

---

## 📑 Master Table of Contents

1. **Section 1: Executive Summary, Research Scope & System Overview**
2. **Section 2: Physics, Orbital Sensing & Radiometry of Sentinel-2**
3. **Section 3: Multispectral Band Math & 16-Channel Feature Engineering**
4. **Section 4: Multispectral U-Net & Pretrained Weight Expansion ($3 \rightarrow 16$)**
5. **Section 5: Progressive Super-Resolution (PSISRNet) & Advanced Architectures (ColNet, UNetFormer, FarSeg)**
6. **Section 6: Loss Functions, Wavelet Edges & Optimization Theory**
7. **Section 7: Sliding-Window Tiling & 2D Linear Feather Blending**
8. **Section 8: The 4-Phase Engineering Methodology & Dataset Engineering (Scene-Level Split)**
9. **Section 9: Native C++17 OOP Engine (`backend/`) — Deep Code & UML Walkthrough**
10. **Section 10: FastAPI REST Backend Service (`api/`) — Async & Endpoint Walkthrough**
11. **Section 11: PyTorch ML Pipeline & Loaders (`src/`) — Complete Module Walkthrough**
12. **Section 12: Configuration Manifests & Scripts (`configs/` & `scripts/`)**
13. **Section 13: React 18 + TypeScript + Leaflet GIS Frontend (`frontend/`)**
14. **Section 14: Experimental Setup, Local Benchmarks & Scientific Integrity Audit**
15. **Section 15: System Setup, Commands & Viva Defense Compendium (Q&As + References)**

---

# SECTION 1: EXECUTIVE SUMMARY, RESEARCH SCOPE & SYSTEM OVERVIEW

## 1.1 The Three Practical Bottlenecks in Satellite Land Cover Mapping
Land cover maps record what covers the ground—forest, cropland, water, wetland, barren soil, or built-up land—and are essential for environmental monitoring, urban planning, and water management. Earth's land surface spans roughly $148.9\text{ million km}^2$ ($148{,}940{,}000\text{ km}^2$) and changes continuously, making manual cartography or simple index thresholding infeasible at planetary scale. Automatic satellite mapping faces three core bottlenecks:

1. **Spectral Ambiguity in 3-Channel RGB:** Visible light ($400\text{–}700\text{ nm}$) cannot reliably separate spectrally distinct targets. A green golf course and a dense forest appear nearly identical in RGB, whereas Sentinel-2 Near-Infrared (NIR) and Shortwave-Infrared (SWIR) bands separate cellular vegetation structure, moisture, and impervious surfaces cleanly.
2. **Gigapixel Memory Explosion:** A single $100\text{ km} \times 100\text{ km}$ Sentinel-2 scene at $10\text{ m}$ resolution measures roughly $10{,}000 \times 10{,}000$ pixels across $13$ bands ($\approx 2.6\text{ GB}$ as 16-bit integers, and $\approx 6.4\text{ GB}$ as a 16-channel `float32` tensor before network activations). Feeding a full scene directly into a GPU causes immediate Out-Of-Memory (OOM) failure, while downsampling erases narrow $10\text{ m}$ roads and canals.
3. **Coarse Input Spatial Resolution:** Recognition algorithms are reported to perform reliably only when objects span at least $\approx 32 \times 32$ to $64 \times 64$ pixels (Sharma et al., 2025). Below this threshold, critical edge and texture cues vanish before reaching the classifier.

## 1.2 Honest Scope of the GeoSeg Contribution
As explicitly stated in the research paper, **GeoSeg does not propose a new segmentation or super-resolution network architecture**; its models are adapted from established designs. **The contribution of this work lies in the end-to-end integration of these components into a tiled, georeferenced, interactive geospatial platform:**

1. **16-Channel Multispectral U-Net (ResNet-34):** Combines all $13$ Sentinel-2 L2A bands (`B01`–`B12`) with `NDVI`, `NDWI`, and `NDBI`, expanding ImageNet-pretrained `conv1` weights from $3 \rightarrow 16$ channels with $\frac{3}{16}$ response-preserving scaling, trained with compound imbalance losses and a **scene-level split** to prevent spatial leakage.
2. **Tiled Inference with 2D Linear Feather Blending:** Slices large rasters into overlapping $512 \times 512$ tiles, blends softmax probability maps via 2D linear distance ramps, and exports a **CRS- and affine-preserving GeoTIFF** directly loadable in QGIS or ArcGIS.
3. **Progressive Super-Resolution & Multi-Architecture Suite:** Implements **PSISRNet** ($2\times \rightarrow 4\times \rightarrow 8\times$ cascade with correlation filters trained on AID), alongside **ColNet** (joint SR + 30-class segmentation with 2D Haar wavelet & Sobel edge loss), **UNetFormer**, and **FarSeg** (verified end-to-end in local pipeline runs).
4. **Full-Stack Delivery Platform:** Unifies a **FastAPI** asynchronous REST backend, a **7-page React 18 + TypeScript + Leaflet GIS** web client, and a **C++17 OOP engine** (`backend/`) accessible via CLI, `pybind11`, and `/api/cpp-engine/run`.

## 1.3 End-to-End Inference Pipeline Flow Diagram

<p align="center">
  <img src="asset/guide/flow_inference_pipeline.svg" width="100%" alt="End-to-End GeoSeg Inference Flow Diagram" />
</p>

---

# SECTION 2: PHYSICS, ORBITAL SENSING & RADIOMETRY OF SENTINEL-2

<p align="center">
  <img src="asset/orbital.svg" width="100%" alt="Sentinel-2 Orbital Sensing Infographic" />
</p>

## 2.1 Electromagnetic Spectrum & Surface Reflectance Physics
Light propagates as electromagnetic waves governed by $c = \lambda \nu$ ($c \approx 3 \times 10^8\text{ m/s}$). Different Earth materials reflect and absorb solar energy differently across wavelengths, producing diagnostic **spectral signatures**:

<p align="center">
  <img src="asset/spectral_signature.svg" width="100%" alt="Surface Spectral Reflectance Curves Infographic" />
</p>

1. **Visible Spectrum ($400\text{–}700\text{ nm}$):** Blue (`B02`, $490\text{ nm}$), Green (`B03`, $560\text{ nm}$), Red (`B04`, $665\text{ nm}$). Chlorophyll $a$ and $b$ absorb blue and red light strongly for photosynthesis while reflecting green.
2. **Red Edge ($705\text{–}783\text{ nm}$):** `B05`, `B06`, `B07` capture the steep reflectance transition between red chlorophyll absorption and near-infrared cellular scattering—vital for Leaf Area Index (LAI), plant stress, and crop separation.
3. **Near-Infrared / NIR ($842\text{–}865\text{ nm}$):** `B08`, `B8A`. Healthy leaf spongy mesophyll scatters $40\%\text{–}60\%$ of NIR radiation, whereas open water absorbs nearly $100\%$, creating sharp land–water contrast.
4. **Shortwave-Infrared / SWIR ($1610\text{–}2190\text{ nm}$):** `B11`, `B12`. Highly sensitive to leaf/soil moisture, mineral composition, burn scars, and urban concrete/asphalt vs. vegetation.

## 2.2 Atmospheric Scattering & Level-2A Calibration
* **Rayleigh Scattering** ($d \ll \lambda$, intensity $\propto \lambda^{-4}$): Scatters shorter blue wavelengths severely, causing atmospheric haze in `B01` and `B02`.
* **Mie Scattering** ($d \approx \lambda$): Caused by aerosols, dust, smoke, and water droplets.
* **L1C (TOA) vs. L2A (BOA):** GeoSeg consumes **Level-2A Bottom-of-Atmosphere (BOA)** surface reflectance products (atmospherically corrected via Sen2Cor), scaled by $10{,}000$ in integer GeoTIFFs so that identical physical surfaces retain comparable reflectance across dates and viewing angles.

## 2.3 Complete 16-Channel Sentinel-2 L2A & Index Matrix

<p align="center">
  <img src="asset/guide/sentinel2_band_matrix.svg" width="100%" alt="Sentinel-2 13-Band and 3-Index 16-Channel Matrix Infographic" />
</p>

| Channel | Name | Central $\lambda$ | Bandwidth | Native GSD | SNR | Primary Role in GeoSeg |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **1** | **B01** | $443\text{ nm}$ | $20\text{ nm}$ | $60\text{ m}$ | 129 | Coastal aerosol & atmospheric correction |
| **2** | **B02** | $490\text{ nm}$ | $65\text{ nm}$ | $10\text{ m}$ | 154 | Visible Blue: soil/vegetation separation, snow |
| **3** | **B03** | $560\text{ nm}$ | $35\text{ nm}$ | $10\text{ m}$ | 168 | Visible Green: peak green reflectance, **NDWI numerator** |
| **4** | **B04** | $665\text{ nm}$ | $30\text{ nm}$ | $10\text{ m}$ | 142 | Visible Red: chlorophyll absorption, **NDVI denominator** |
| **5** | **B05** | $705\text{ nm}$ | $15\text{ nm}$ | $20\text{ m}$ | 117 | Red Edge 1: early vegetation stress & crops |
| **6** | **B06** | $740\text{ nm}$ | $15\text{ nm}$ | $20\text{ m}$ | 89 | Red Edge 2: Leaf Area Index (LAI) estimation |
| **7** | **B07** | $783\text{ nm}$ | $20\text{ nm}$ | $20\text{ m}$ | 105 | Red Edge 3: canopy chlorophyll saturation |
| **8** | **B08** | $842\text{ nm}$ | $115\text{ nm}$ | $10\text{ m}$ | 174 | Broad NIR: biomass & **NDVI / NDWI / NDBI anchor** |
| **9** | **B8A** | $865\text{ nm}$ | $20\text{ nm}$ | $20\text{ m}$ | 72 | Narrow NIR: water vapor calibration |
| **10** | **B09** | $945\text{ nm}$ | $20\text{ nm}$ | $60\text{ m}$ | 114 | Water vapor column absorption |
| **11** | **B10** | $1375\text{ nm}$ | $30\text{ nm}$ | $60\text{ m}$ | 50 | Shortwave Cirrus: thin high-altitude ice cloud |
| **12** | **B11** | $1610\text{ nm}$ | $90\text{ nm}$ | $20\text{ m}$ | 100 | SWIR 1: moisture & **NDBI built-up numerator** |
| **13** | **B12** | $2190\text{ nm}$ | $180\text{ nm}$ | $20\text{ m}$ | 117 | SWIR 2: soil mineralogy, geology, burn scars |
| **14** | **NDVI** | Derived | — | $10\text{ m}$ | — | Normalized Difference Vegetation Index |
| **15** | **NDWI** | Derived | — | $10\text{ m}$ | — | Normalized Difference Water Index |
| **16** | **NDBI** | Derived | — | $10\text{ m}$ | — | Normalized Difference Built-up Index |

---

# SECTION 3: MULTISPECTRAL BAND MATH & 16-CHANNEL FEATURE ENGINEERING

<p align="center">
  <img src="asset/spectral_indices.svg" width="100%" alt="NDVI NDWI NDBI Physical Spectral Indices Infographic" />
</p>

## 3.1 Radiometric Normalization (Paper Eq. 1)
Raw Level-2A Digital Numbers ($\text{DN}_{\text{L2A}}$) are normalized to physical surface reflectance $\rho \in [0, 1]$ and clamped against sensor overshoots or negative atmospheric correction residuals:
$$\rho = \min\!\left(\max\!\left(\frac{\text{DN}_{\text{L2A}}}{10{,}000},\; 0\right),\; 1\right) \tag{1}$$

The 13 raw bands are strictly ordered as `[B01, B02, B03, B04, B05, B06, B07, B08, B8A, B09, B10, B11, B12]`.

## 3.2 Normalized Difference Spectral Indices (Paper Eqs. 2–4)
Three physically grounded indices are appended along the channel dimension (`13 → 16` channels):

$$\text{NDVI} = \frac{\rho_{\text{B08}} - \rho_{\text{B04}}}{\rho_{\text{B08}} + \rho_{\text{B04}} + \varepsilon} \tag{2}$$

$$\text{NDWI} = \frac{\rho_{\text{B03}} - \rho_{\text{B08}}}{\rho_{\text{B03}} + \rho_{\text{B08}} + \varepsilon} \tag{3}$$

$$\text{NDBI} = \frac{\rho_{\text{B11}} - \rho_{\text{B08}}}{\rho_{\text{B11}} + \rho_{\text{B08}} + \varepsilon} \tag{4}$$

with $\varepsilon = 10^{-6}$.

> [!IMPORTANT]
> **Why $\varepsilon = 10^{-6}$ and Why Indices Are Features (Not Labels):**  
> In cloud shadows or sensor dropouts, both NIR and Red can equal $0$; a $0/0$ division yields `NaN`, which propagates through CUDA mixed-precision backpropagation and destroys network weights. Furthermore, as noted in Paper §3.2, spectral indices serve as **informative input features rather than hard class labels**, since single-index thresholds remain sensitive to clouds, shadows, and seasonal surface variations.

### Radiometric & 16-Channel Tensor Assembly Flow

<p align="center">
  <img src="asset/guide/flow_tensor_assembly.svg" width="100%" alt="Radiometric Normalization and 16-Channel Tensor Assembly Flow Diagram" />
</p>

---

# SECTION 4: MULTISPECTRAL U-NET & PRETRAINED WEIGHT EXPANSION ($3 \rightarrow 16$)

## 4.1 Semantic Segmentation Formulation (Paper Eq. 5)
GeoSeg maps every pixel of a $C \times H \times W$ multispectral tensor to one of $K$ land cover classes:
$$f_\theta : \mathbb{R}^{C \times H \times W} \longrightarrow \{0, 1, \dots, K-1\}^{H \times W}, \quad C = 16,\; K = 11 \tag{5}$$
where class `0` denotes Background / No Data.

## 4.2 16-Channel U-Net (ResNet-34 Encoder) Topology

<p align="center">
  <img src="asset/guide/unet_16ch_fleur.svg" width="100%" alt="16-Channel U-Net ResNet-34 Spatial Tensor Flow Infographic" />
</p>

Built via `segmentation_models_pytorch` (`smp.Unet`) around an ImageNet-pretrained **ResNet-34** encoder, a $512 \times 512$ input produces five hierarchical encoder feature maps (Paper §3.3):
* **Stage 0 (`conv1`):** $64$ channels @ $256 \times 256$ $\rightarrow$ Skip Connection 1
* **Stage 1:** $64$ channels @ $128 \times 128$ $\rightarrow$ Skip Connection 2
* **Stage 2:** $128$ channels @ $64 \times 64$ $\rightarrow$ Skip Connection 3
* **Stage 3:** $256$ channels @ $32 \times 32$ $\rightarrow$ Skip Connection 4
* **Stage 4 (Bottleneck):** $512$ channels @ $16 \times 16$ $\rightarrow$ Decoder Bridge
* **Final Decoder Block:** Upsamples $256 \times 256 \rightarrow 512 \times 512$ without a skip connection to emit $[B, 11, 512, 512]$ class logits.

### ResNet-34 Encoder-Decoder & Skip Connection Flow

<p align="center">
  <img src="asset/guide/flow_unet_skip.svg" width="100%" alt="ResNet-34 U-Net Encoder-Decoder and Skip Connection Flow Diagram" />
</p>

## 4.3 Pretrained First-Convolution Expansion ($3 \rightarrow 16$ Channels, Paper Eqs. 6–8)

<p align="center">
  <img src="asset/guide/weight_expansion_infographic.svg" width="100%" alt="3 to 16 Channel Pretrained Weight Expansion Infographic" />
</p>

Randomly initializing a 16-channel `conv1` discards ImageNet's learned edge, Gabor, and gradient filters. Instead, `expand_first_conv()` in `src/models/channel_expand.py` transforms $W_{\text{pre}} \in \mathbb{R}^{64 \times 3 \times 7 \times 7}$ into $W_{\text{new}} \in \mathbb{R}^{64 \times 16 \times 7 \times 7}$:

$$W_{\text{avg}} = \frac{1}{3} \sum_{k=0}^{2} W_{\text{pre}}[:, k, :, :] \tag{6}$$

$$W_{\text{new}}[:, c, :, :] = \frac{3}{16} \cdot W_{\text{avg}}, \quad c = 0, 1, \dots, 15 \tag{7}$$

### Linear Response Conservation Proof (Paper Eq. 8)
When all $16$ input channels carry strongly correlated values $x$ (approximating a grayscale RGB input $R=G=B=x$), the expanded layer produces the **exact same response sum** as the original 3-channel ImageNet layer:
$$\sum_{c=0}^{15} \frac{3}{16} (W_{\text{avg}} * x) = 3 (W_{\text{avg}} * x) = \sum_{k=0}^{2} W_{\text{pre}}[:, k] * x \tag{8}$$
Without the $\frac{3}{16}$ scaling factor, the output response would be $\frac{16}{3} \approx 5.33\times$ too large, pushing downstream BatchNorm and ReLU activations outside their pretrained statistical regime. *(Paper caveat §3.3: No ablation comparing this initialization against random or unscaled initialization has been run yet; it is presented as a mathematical design argument.)*

---

# SECTION 5: PROGRESSIVE SUPER-RESOLUTION (PSISRNET) & ADVANCED ARCHITECTURES

## 5.1 PSISRNet: 3-Stage Progressive Cascade (Paper §3.8, Fig. 4 & 5)

<p align="center">
  <img src="asset/guide/psisrnet_cascade_infographic.svg" width="100%" alt="PSISRNet 3-Stage Progressive Super-Resolution and Local AID Results Infographic" />
</p>

Adapted from Sharma et al. (2025) [*Chemometrics and Intelligent Laboratory Systems 256, 105277*], **PSISRNet** estimates the high-resolution image $I_{\text{SR}} = F(y; \theta)$ directly from a bicubic low-resolution input $y = x_{\downarrow k}$ **with no bicubic residual skip connection** added to the final output (Eqs. 20–21).

* **Entry Layer:** $3 \times 3$ Conv + LeakyReLU mapping 3 RGB channels to $4F$ feature channels.
* **Three Cascading Stages ($64 \times 64 \rightarrow 128 \times 128 \rightarrow 256 \times 256 \rightarrow 512 \times 512$):**
  * **Stage 1 ($2\times$, $4F = 512$ ch):** 3 UBCF blocks (**no BatchNorm**) + `ConvTranspose2d` ($4\times 4$, stride 2) + $3\times 3$ RGB head clamped to $[0, 1]$.
  * **Stage 2 ($4\times$, $2F = 256$ ch):** 3 UBCF blocks (**with BatchNorm**) + `ConvTranspose2d` ($4\times 4$, stride 2) + $3\times 3$ RGB head clamped to $[0, 1]$.
  * **Stage 3 ($8\times$, $F = 128$ ch):** 3 UBCF blocks (**with BatchNorm**) + **PixelShuffle ($\times 2$)** + $3\times 3$ RGB head clamped to $[0, 1]$.
* **Parameter Count Note (Paper §3.8):** `src/train_psisr.py` hardcodes $F = 128$ (**22,910,345 parameters** $\approx 22.9\text{ M}$), whereas `configs/psisr_aid.yaml` specifies $F = 64$ ($5.75\text{ M}$ parameters) and `ColNet` uses $F = 32$ for its SR branch.

### Inside the UBCF Block: Dilated Convolutions & Sub-Pixel Shuffle
Each **Upscaling Block with Correlation Filter (UBCF)** alternates standard $3\times 3$ convolutions with dilated convolutions (to widen receptive fields without downsampling) alongside a learnable **$5\times 5$ depthwise Correlation Filter ($CF_i$)** that eliminates dilated-grid blind spots, fused via a $1\times 1$ convolution (Paper Eqs. 22–24):

$$x_{i+1} = \text{Conv}_{1\times 1}\!\left(\left[\, F(x_i; k_w, n),\; CF_i \,\right]\right) \tag{22}$$

$$k_{\text{eff}} = k + (k - 1)(n - 1), \qquad \text{RF} = 1 + \sum_{l=1}^{L} (k_l - 1) n_l \tag{23–24}$$

<p align="center">
  <img src="asset/dilated_conv.svg" width="49%" alt="Dilated Convolution Receptive Field Infographic" />
  <img src="asset/subpixel_shuffle.svg" width="49%" alt="PixelShuffle Sub-Pixel Convolution Infographic" />
</p>

## 5.2 ColNet, UNetFormer & FarSeg Architectures (Paper §3.9)

<p align="center">
  <img src="asset/guide/colnet_unetformer_farseg.svg" width="100%" alt="ColNet UNetFormer and FarSeg Comparison Infographic" />
</p>

### 1. ColNet (Collaborative Joint SR + 30-Class Segmentation)
* **Dual One-Way Architecture:** Pairs a `PSISRNet` branch ($F=32$) with a separate LR segmentation stem ($3 \rightarrow 64 \rightarrow 128$ ch, second conv stride 2). Information flows **one way only** (the SR branch never receives segmentation features).
* **Gated CTAF Fusion (Eq. 34):** Both branches project to $128$ channels ($F'_{\text{sr}}, F'_{\text{seg}}$) via $1\times 1$ Conv+BN+ReLU, and a learned spatial gate $g \in (0, 1)$ mixes them before the 30-class segmentation head and bilinear upsampling to $8\times$:
  $$g = \sigma\!\left(\text{BN}\!\left(\text{Conv}_{3\times 3}([F'_{\text{sr}}, F'_{\text{seg}}])\right)\right), \qquad F_{\text{fused}} = g \odot F'_{\text{seg}} + (1 - g) \odot F'_{\text{sr}} \tag{34}$$

### 2. UNetFormer (ISPRS 2022)
* **Encoder–Decoder:** 4-stage ResNet-style encoder ($64, 128, 256, 512$ ch), $1\times 1$ lateral projections, top-down bilinear upsampling + skip concatenation + $3\times 3$ conv, and a **Global–Local Transformer Block (GLTB)** at every decoder level.
* **Dual Attention (Eqs. 36–37):** Combines a **Local branch** (depthwise $3\times 3$ Conv + BN + GELU) with a **Global branch** (4-head Spatial-Reduction Multi-Head Self-Attention with reduction ratios $r = 1, 2, 2, 4$ from deepest to shallowest level; no attention windows or relative position bias):
  $$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{Q K_r^T}{\sqrt{d_h}}\right) V_r, \qquad \text{Out} = x + \text{Local}(x) + \text{Proj}(\text{Attention}) \tag{36–37}$$

### 3. FarSeg (CVPR 2020 / IEEE TPAMI 2023)
* **Asymmetric FPN + FSRM (Eq. 38):** Uses the same 4-stage encoder ($64 \dots 512$ ch) with $1\times 1$ lateral convolutions, top-down addition, $3\times 3$ smoothing, and a **Foreground-Scene Relation Module** that computes a global average-pooled scene embedding $s$ to suppress vast background clutter:
  $$r_i = \sigma\!\left(\frac{\langle \psi(f_i),\; \phi(s) \rangle}{\sqrt{d}}\right), \qquad f'_i = f_i \odot r_i + \gamma(s) \tag{38}$$
  *(Implementation note: `src/models/farseg.py` uses cross-entropy with label smoothing `0.1` rather than the original paper's foreground-aware optimization loss.)*

### Attention & Fusion Signal Flow (ColNet, UNetFormer, FarSeg)

<p align="center">
  <img src="asset/guide/flow_attention_fusion.svg" width="100%" alt="ColNet CTAF, UNetFormer GLTB, and FarSeg FSRM Signal Flow Diagram" />
</p>

---

# SECTION 6: LOSS FUNCTIONS, WAVELET EDGES & OPTIMIZATION THEORY

<p align="center">
  <img src="asset/guide/loss_landscape_infographic.svg" width="100%" alt="Class Imbalance and Compound Loss Architecture Infographic" />
</p>

## 6.1 Segmentation Imbalance Losses (Paper Eqs. 9–13)
Earth observation pixels are heavily skewed ($>70\%$ forest/grass, $10\text{–}15\%$ urban, $2\text{–}5\%$ water/wetland, $<1\%$ snow/barren). Naive Cross-Entropy achieves $\approx 85\%$ accuracy by predicting dominant classes everywhere. GeoSeg supports:

* **Class-Weighted Cross-Entropy (Eqs. 9–10):**
  $$w_k = \frac{1}{\log(1.02 + f_k)}, \qquad \mathcal{L}_{\text{CE}} = -\frac{1}{N} \sum_{i=1}^{N} \sum_{k=1}^{K} w_k y_{i,k} \log q_{i,k} \tag{9–10}$$
* **Multi-Class Soft Dice Loss (Eq. 11):**
  $$\mathcal{L}_{\text{Dice}} = 1 - \frac{1}{K} \sum_{k=1}^{K} \frac{2\sum_i q_{i,k} y_{i,k} + \varepsilon}{\sum_i q_{i,k}^2 + \sum_i y_{i,k}^2 + \varepsilon} \tag{11}$$
* **Multi-Class Tversky Loss (Eq. 12 — Phase 2 with $\alpha=0.25, \beta=0.75$):**
  $$\mathcal{L}_{\text{Tversky}} = 1 - \frac{1}{K} \sum_{k=1}^{K} \frac{\text{TP}_k + \varepsilon}{\text{TP}_k + \alpha \text{FP}_k + \beta \text{FN}_k + \varepsilon} \tag{12}$$
  Setting $\beta = 0.75 > \alpha = 0.25$ penalizes false negatives heavily, boosting recall on narrow rivers and roads.
* **Combined `dice_ce` Loss (Eq. 13 — Phase 3 Default):**
  $$\mathcal{L}_{\text{dice\_ce}} = \mathcal{L}_{\text{Dice}} + \mathcal{L}_{\text{CE}} \tag{13}$$

## 6.2 PSISRNet Adaptive Per-Scale Loss & Quality Metrics (Paper Eqs. 26–31)
Each PSISRNet stage $s \in \{2, 4, 8\}$ computes pixel-wise MSE and structural SSIM loss independently, weighted adaptively without cross-stage loss carry-over:

$$\mathcal{L}_{\text{MSE}} = \frac{1}{N}\sum_{i=1}^{N}(x_{t,i} - x_{r,i})^2, \qquad \mathcal{L}_{\text{SSIM}} = \frac{1}{2}\!\left(1 - \mathbb{E}[\text{SSIM}(I_{\text{ref}}, I_{\text{SR}})]\right) \tag{26–27}$$

$$L_i = w_i \mathcal{L}_{\text{MSE}, i} + u_i \mathcal{L}_{\text{SSIM}, i}, \quad w_i = \frac{\mathcal{L}_{\text{MSE}}}{\mathcal{L}_{\text{MSE}} + \mathcal{L}_{\text{SSIM}}}, \quad u_i = 1 - w_i \tag{28}$$

$$L_{\text{total}} = L_2 + L_4 + L_8 \tag{29}$$

Quality evaluation uses **PSNR** (computed on the luminance $Y$ channel on $[0, 255]$) and **SSIM** (Eqs. 30–31), plus Normalized Cross-Correlation $\rho(A, B)$ (Eq. 25, used only as an evaluation metric).

## 6.3 2D Haar Wavelet & Sobel Edge Loss in ColNet (Paper Eqs. 32–35)

<p align="center">
  <img src="asset/guide/haar_sobel_wavelet_infographic.svg" width="100%" alt="2D Haar Wavelet Sub-Band and Sobel Edge Loss Infographic" />
</p>

> [!NOTE]
> **Exact Scope of Haar Wavelets (Paper §3.9):**  
> Haar wavelets are used in GeoSeg **only inside the loss function of ColNet at the $8\times$ output**, not as a separate branch of standalone PSISRNet.

For every non-overlapping $2 \times 2$ block $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$, the orthonormal single-level 2D Haar DWT produces four sub-bands:
$$LL = \frac{a+b+c+d}{2}, \quad LH = \frac{a+b-c-d}{2}, \quad HL = \frac{a-b+c-d}{2}, \quad HH = \frac{a-b-c+d}{2} \tag{32}$$

Combined with the $3\times 3$ Sobel gradient magnitude $G(I) = \sqrt{g_x^2 + g_y^2 + 10^{-6}}$ (kernels scaled by $1/4$):
$$\mathcal{L}_{\text{wavelet}} = 0.1 \cdot \text{mean}_{B \in \{LH, HL, HH\}} |B(I_{\text{SR}}) - B(x)| + 0.05 \cdot \text{mean}|G(I_{\text{SR}}) - G(x)| \tag{33}$$

$$\mathcal{L}_{\text{joint}} = \lambda_{\text{sr}}\mathcal{L}_{\text{SR}} + \lambda_{\text{wavelet}}\mathcal{L}_{\text{wavelet}} + \lambda_{\text{seg}}\mathcal{L}_{\text{seg}}, \quad (\lambda_{\text{sr}}=1,\; \lambda_{\text{wavelet}}=0.1,\; \lambda_{\text{seg}}=1) \tag{35}$$

## 6.4 Optimization & Training Stability (Paper §3.5, Eq. 14)
* **Optimizer:** `AdamW` with decoupled weight decay $\lambda = 10^{-4}$ (segmentation & comparison models) or `Adam` (PSISRNet).
* **Cosine Annealing LR (Eq. 14):** $\eta_t = \eta_{\min} + \frac{1}{2}(\eta_{\max} - \eta_{\min})(1 + \cos(\pi T_{\text{cur}} / T_{\max}))$ (e.g., $\eta_{\max}=10^{-3} \rightarrow \eta_{\min}=10^{-6}$).
* **Stability Guards:** PyTorch AMP (`GradScaler`), gradient clipping (`max_norm=1.0`), pre-build channel/class configuration validation, best-model tracker seeding on resume, and deterministic `seed=42` in Phase 1–3 (`src/train.py`). *(Note: no seeds were fixed in the AID scripts `train_psisr.py` / `train_all_advanced.py`.)*

---

# SECTION 7: SLIDING-WINDOW TILING & 2D LINEAR FEATHER BLENDING

<p align="center">
  <img src="asset/guide/feather_blending_infographic.svg" width="100%" alt="Sliding-Window Tiling and 2D Linear Feather Blending Infographic" />
</p>

## 7.1 Grid Decomposition & Seam Elimination (Paper §3.6, Eqs. 15–19)
A $10{,}000 \times 10{,}000 \times 16$ `float32` scene already occupies $\approx 6.4\text{ GB}$ before intermediate feature activations. GeoSeg slices the raster into tiles of size $S \in \{256, 512, 1024\}$ (default $512$) with overlap $O \in \{0, 32, 64\}$ (default $32$), yielding stride $s = S - O$ (default $480$):
$$n_{\text{tiles}} = \left\lceil \frac{N - S}{s} \right\rceil + 1 \tag{15}$$
Edge tiles are zero-padded to $S \times S$ and their true valid window $(tw, th)$ is tracked.

Because convolutions near tile boundaries see partial receptive fields, direct pasting causes grid seams. `create_feather_weights()` in `src/infer.py` builds a 1D linear ramp and its 2D outer product:

$$w_{\text{1D}}(x) = \begin{cases} x / O, & 0 \le x < O \\ 1, & O \le x \le S - O \\ (S - x) / O, & S - O < x \le S \end{cases}, \qquad W_{\text{2D}}(y, x) = w_{\text{1D}}(y) \cdot w_{\text{1D}}(x) \tag{16–17}$$

Each tile's softmax probabilities $P_k \in \mathbb{R}^{K \times S \times S}$ at global coordinates $(y_k, x_k)$ are accumulated and normalized:

$$A_{\text{prob}}[:, y_k:y_k+S,\; x_k:x_k+S] \mathrel{+}= P_k \odot W_{\text{2D}}, \qquad A_w[y_k:y_k+S,\; x_k:x_k+S] \mathrel{+}= W_{\text{2D}} \tag{18}$$

$$\text{Class}(y, x) = \arg\max_{c} \left( \frac{A_{\text{prob}}[c, y, x]}{A_w[y, x] + 10^{-6}} \right) \tag{19}$$

With $s = S - O$, adjacent tile ramps sum to **exactly $1.0$** inside the overlap (and at 4-tile corners by separability). **Limitation (Paper §3.6 & §7):** Outer scene border pixels covered by only a single tile receive ramp weights near $0$; adding a minimum edge-weight floor is a planned refinement.

### Tiled Inference & GeoTIFF Export Loop Flow

<p align="center">
  <img src="asset/guide/flow_tiled_loop.svg" width="100%" alt="Sliding-Window Tiled Inference and Feather Accumulation Loop Flow Diagram" />
</p>

---

# SECTION 8: THE 4-PHASE METHODOLOGY & DATASET ENGINEERING

## 8.1 Progressive 4-Phase Engineering Roadmap

<p align="center">
  <img src="asset/guide/four_phase_roadmap.svg" width="100%" alt="GeoSeg 4-Phase Progressive Engineering Methodology Infographic" />
</p>

<p align="center">
  <img src="asset/guide/flow_four_phases.svg" width="100%" alt="4-Phase Progressive Validation Gateway Flow Diagram" />
</p>

## 8.2 Spatial Autocorrelation & Scene-Level Split (Paper §3.7)

<p align="center">
  <img src="asset/guide/scene_leakage_infographic.svg" width="100%" alt="Spatial Autocorrelation and Scene-Level Split Protection Infographic" />
</p>

In satellite imagery, adjacent patches are strongly autocorrelated. Splitting patches randomly leaks identical geographic landscapes into both training and validation sets. In `src/datasets/sen12ms.py`, `_scene_level_split()` groups patches by `ROIs<season>_<scene_id>`, shuffles **scene IDs** with `seed=42`, and assigns entire scenes to train ($80\%$) or validation ($20\%$).

## 8.3 Datasets & Land Cover Classification Schemes (Paper Table 4)

<p align="center">
  <img src="asset/aid_grid.svg" width="49%" alt="AID 30-Class Aerial Dataset Grid Infographic" />
  <img src="asset/worldcover_palette.svg" width="49%" alt="Land Cover Classification Color Palette Infographic" />
</p>

| Dataset | Used For | Content & Preprocessing | Split Strategy |
| :--- | :--- | :--- | :--- |
| **EuroSAT** | Phase 1 | 13-band Sentinel-2 patches, 10 classes | 80/20, batch size 64 |
| **DeepGlobe** | Phase 2 | RGB, 7 classes (`6=Unknown` ignored); $512\times 512$ hard-class window miner favoring water/rangeland | — |
| **SEN12MS** | Phases 3, 4 | 13-band Sentinel-2, 17 IGBP classes remapped to 11 (`0=Bg`, `1=Forest`, `2=Shrubland`, `3=Savanna`, `4=Grassland`, `5=Wetlands`, `6=Croplands`, `7=Urban`, `8=Snow/Ice`, `9=Barren`, `10=Water`) | 80/20 **by scene** (`seed=42`) |
| **Earth Engine AOIs** | Phase 4 | Cloud-filtered ($\le 10\%$) L2A median composite or synthetic 13-band EPSG:4326 fallback | Inference only |
| **AID** | PSISRNet, ColNet, UNetFormer, FarSeg | 10,000 aerial scenes ($600\times 600$ px, 30 classes); random $512\times 512$ train crops + flips/rotations; bicubic $64\times 64$ LR & $128/256$ targets | 80/20 stratified by class ($8{,}000 / 2{,}000$); **no test set** |

> [!WARNING]
> **Random Labels in Comparison Runs & Synthetic Generators (Paper §5.1):**  
> The repository includes a synthetic SEN12MS generator (`SyntheticSEN12MSDataset`) and synthetic 13-band AOI generator for offline development; synthetic outputs must be kept strictly separate from real-data validation. Furthermore, the 30-class segmentation targets used in `train_all_advanced.py` (ColNet, UNetFormer, FarSeg) are **uniformly sampled random pixel labels**—not derived from AID—so their segmentation metrics test code execution only.

---

# SECTION 9: NATIVE C++17 OOP ENGINE (`backend/`) — DEEP CODE & UML WALKTHROUGH

<p align="center">
  <img src="asset/guide/cpp17_oop_exact.svg" width="100%" alt="Native C++17 OOP Engine Exact Class Hierarchy Infographic" />
</p>

The native C++17 engine (`backend/`) builds as a static library (`geoseg_lib`), a standalone CLI verification binary (`geoseg_backend`), and an optional `pybind11` Python extension module. It implements all **7 core OOP paradigms**: Abstraction, Polymorphism, Encapsulation, Operator Overloading, Templates, RAII, and the Factory Pattern.

> [!NOTE]
> **Execution Path Clarification (Paper §4 & §6.4):**  
> Production tiled inference (`src/infer.py`) executes tiling and 2D feather blending in Python + PyTorch. The C++17 engine is invoked via `POST /api/cpp-engine/run`, the standalone CLI, and `pybind11` bindings. The doc-cited $4.8\times$ NumPy speedup lacks a recorded hardware profile and was not re-measured in the paper.

### C++17 UML Class & Inheritance Flow

<p align="center">
  <img src="asset/guide/flow_cpp_classes.svg" width="100%" alt="Native C++17 UML Class and Inheritance Diagram" />
</p>

### Module Summary (`backend/`)
* [`backend/include/types.hpp`](file:///d:/COODING/Projects/Project%20Exibition/backend/include/types.hpp): `Image<T>` (`PixelU16`, `PixelF32`, `PixelU8`) with contiguous CHW layout (`c*H*W + y*W + x`), bounds-checked `at()`, `crop()`, element-wise operators (`+`, `-`, `*`, `/`), and compile-time `if constexpr (std::is_floating_point_v<T>)` safe division ($\varepsilon=10^{-6}$ for floats, zero-guard for ints), plus WGS-84 `BoundingBox`.
* [`backend/include/image_processor.hpp`](file:///d:/COODING/Projects/Project%20Exibition/backend/include/image_processor.hpp): Pure virtual `ImageProcessor` base class (`ProcessorPtr = std::unique_ptr<ImageProcessor>`) with deleted copy constructor/assignment to prevent object slicing.
* [`backend/include/spectral_index.hpp`](file:///d:/COODING/Projects/Project%20Exibition/backend/include/spectral_index.hpp): Polymorphic `NDVI`, `NDWI`, `NDBI` classes + `createIndex(name)` Factory function.
* [`backend/include/band_math.hpp`](file:///d:/COODING/Projects/Project%20Exibition/backend/include/band_math.hpp): `BandMathEngine` encapsulating band ordering and index registry to stack $N$ bands + $M$ indices.
* [`backend/include/tile_manager.hpp`](file:///d:/COODING/Projects/Project%20Exibition/backend/include/tile_manager.hpp): `TileManager` computing sliding-window `Tile` grids with zero-padding and stitching classification maps.
* [`backend/include/geotiff_handler.hpp`](file:///d:/COODING/Projects/Project%20Exibition/backend/include/geotiff_handler.hpp): RAII raster handle + `RasterMetadata` (CRS, 6-element affine transform, bounds).
* [`backend/bindings/pybind_module.cpp`](file:///d:/COODING/Projects/Project%20Exibition/backend/bindings/pybind_module.cpp) & [`backend/CMakeLists.txt`](file:///d:/COODING/Projects/Project%20Exibition/backend/CMakeLists.txt): `pybind11` NumPy bridge and C++17 CMake build.

---

# SECTION 10: FASTAPI REST BACKEND SERVICE (`api/`) — ASYNC & ENDPOINT WALKTHROUGH

<p align="center">
  <img src="asset/guide/fullstack_fastapi_react_cpp.svg" width="100%" alt="Full-Stack React FastAPI PyTorch and C++17 Blueprint Infographic" />
</p>

The FastAPI service (`api/server.py`, Pydantic v2 `api/schemas.py`, and 6 route modules in `api/routes/`) executes long-running training and tiled inference jobs asynchronously in background threads/subprocesses.

### Complete REST Endpoint Reference (Paper Table 3)

| Method | Endpoint | Router File | Purpose & Security / Validation Guards |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | `api/server.py` | Returns API status and PyTorch CUDA GPU discovery |
| `POST` | `/api/training/start` | `api/routes/training.py` | Validates YAML config path; launches unbuffered `src/train.py` subprocess |
| `GET, POST` | `/api/training/status`, `/stop` | `api/routes/training.py` | Regex-parses live epoch/loss/mIoU history; terminates training safely |
| `POST` | `/api/inference/predict` | `api/routes/inference.py` | Uploads `.tif`/`.tiff` ($\le 100\text{ MB}$), checks checkpoint path traversal, returns ticket |
| `GET` | `/api/inference/result/{job_id}` | `api/routes/inference.py` | Polled every 2s by client for job status, class distribution & preview URLs |
| `GET` | `/api/results/...` | `api/routes/results.py` | Lists predictions; path-safe GeoTIFF download; thread-safe `FigureCanvasAgg` PNG preview; lists checkpoints |
| `POST` | `/api/aoi/export` | `api/routes/aoi.py` | Validates lat/lon bounds & date order; exports GEE $\le 10\%$ cloud composite or synthetic 13-band GeoTIFF |
| `POST` | `/api/cpp-engine/run` | `api/routes/cpp_engine.py` | Runs compiled C++17 binary and reports execution timing & throughput |
| `GET, POST` | `/api/sr/...` | `api/routes/super_resolution.py` | Paper metadata, 30-class AID sample gallery, reference benchmarks, and PSISRNet upscaling |

> [!CAUTION]
> **Deployment Security Note (Paper §4 & §7):**  
> CORS is restricted to local Vite/dev ports (`5173`, `3000`), upload sizes are capped at $100\text{ MB}$, and file routes guard against path traversal (`is_relative_to`). However, **the API currently has no authentication**, so a public hosted deployment requires adding auth, rate quotas, and execution timeouts.

### Async Training & Inference Sequence Flow

<p align="center">
  <img src="asset/guide/flow_async_sequence.svg" width="100%" alt="Async FastAPI and React Inference Sequence Flow Diagram" />
</p>

---

# SECTION 11: PYTORCH ML PIPELINE & LOADERS (`src/`) — COMPLETE MODULE WALKTHROUGH

```
src/
├── train.py                    # Phase 1–3 unified training (AMP, AdamW, Cosine, seed=42)
├── train_psisr.py              # PSISRNet 3-stage training (F=128, Adam 1e-4, AID)
├── train_joint.py              # ColNet multi-task training runner
├── infer.py                    # Sliding-window tiled inference + create_feather_weights()
├── models/
│   ├── segmentation.py         # smp.Unet / DeepLabV3Plus / FPN + compound losses
│   ├── channel_expand.py       # expand_first_conv() 3 -> 16 scaling by 3/16
│   ├── simple_cnn.py           # Phase 1 13-band EuroSAT classifier
│   ├── psisr.py                # PSISRNet (UBCF + ConvTranspose + PixelShuffle)
│   ├── colnet.py               # ColNet + CTAF gated fusion + JointColNetLoss
│   ├── unetformer.py           # UNetFormer + GLTB (Local DWConv + Global SR-MHSA)
│   ├── farseg.py               # FarSeg + Asymmetric FPN + FSRM
│   └── resnet_cf.py            # ResNet-CF backbone variant
├── transforms/
│   ├── band_math.py            # NumPy & PyTorch NDVI, NDWI, NDBI (eps=1e-6)
│   ├── normalization.py        # sentinel2_normalize() DN / 10000 clamped [0,1]
│   ├── augmentations.py        # Kornia GPU spatial flips & rotations
│   └── wavelet.py              # 2D Haar DWT / IDWT & Sobel Edge Gradient Loss
├── datasets/
│   ├── eurosat.py              # Phase 1 EuroSAT 13-band wrapper
│   ├── deepglobe.py            # Phase 2 DeepGlobe 7-class + hard-class window miner
│   ├── sen12ms.py              # Phase 3 SEN12MS 11-class + _scene_level_split()
│   ├── aid.py                  # AID 30-class loader (8000/2000 stratified)
│   └── aoi.py                  # Phase 4 AOI tile dataset definitions
└── utils/
    ├── checkpoint.py           # State dict save/load + BestModelTracker
    ├── metrics.py              # torchmetrics JaccardIndex (mIoU), Accuracy, PSNR/SSIM (Y)
    ├── logging.py              # TensorBoard & console telemetry
    └── visualization.py        # Color palettes & comparison overlays
```

### Key Code Links
* Segmentation training loop & config validator: [`src/train.py`](file:///d:/COODING/Projects/Project%20Exibition/src/train.py)
* Tiled inference & `create_feather_weights()`: [`src/infer.py`](file:///d:/COODING/Projects/Project%20Exibition/src/infer.py)
* Weight expansion (`3/16` scaling): [`src/models/channel_expand.py`](file:///d:/COODING/Projects/Project%20Exibition/src/models/channel_expand.py)
* PSISRNet cascade: [`src/models/psisr.py`](file:///d:/COODING/Projects/Project%20Exibition/src/models/psisr.py) and [`src/train_psisr.py`](file:///d:/COODING/Projects/Project%20Exibition/src/train_psisr.py)
* ColNet, UNetFormer, FarSeg & Wavelet loss: [`src/models/colnet.py`](file:///d:/COODING/Projects/Project%20Exibition/src/models/colnet.py), [`src/models/unetformer.py`](file:///d:/COODING/Projects/Project%20Exibition/src/models/unetformer.py), [`src/models/farseg.py`](file:///d:/COODING/Projects/Project%20Exibition/src/models/farseg.py), [`src/transforms/wavelet.py`](file:///d:/COODING/Projects/Project%20Exibition/src/transforms/wavelet.py)
* Scene-level split & IGBP remapping: [`src/datasets/sen12ms.py`](file:///d:/COODING/Projects/Project%20Exibition/src/datasets/sen12ms.py)

---

# SECTION 12: CONFIGURATION MANIFESTS & SCRIPTS (`configs/` & `scripts/`)

### Configuration Summary

| Config File | Target | Key Hyperparameters |
| :--- | :--- | :--- |
| [`configs/phase1_eurosat.yaml`](file:///d:/COODING/Projects/Project%20Exibition/configs/phase1_eurosat.yaml) | EuroSAT | `simple_cnn`, 13→10 ch, 5 ep, batch 64, lr `1e-3`, `cross_entropy`, `amp: false` |
| [`configs/phase2_deepglobe.yaml`](file:///d:/COODING/Projects/Project%20Exibition/configs/phase2_deepglobe.yaml) | DeepGlobe | `unet` (`resnet34`), 3→7 ch (ignore `6`), 10 ep, batch 8, lr `2.5e-4`, `tversky_ce`, `amp: true` |
| [`configs/phase3_multispectral.yaml`](file:///d:/COODING/Projects/Project%20Exibition/configs/phase3_multispectral.yaml) | SEN12MS | `unet` (`resnet34`), 16→11 ch (`expand_pretrained: true`), 15 ep, batch 8, lr `1e-3`, `dice_ce`, `cosine`, `amp: true` |
| [`configs/phase4_aoi.yaml`](file:///d:/COODING/Projects/Project%20Exibition/configs/phase4_aoi.yaml) | AOI Inference | `tile_size: 512`, `overlap: 32`, `batch_size: 4`, `use_indices: true`, `reflectance_scale: 10000.0` |
| [`configs/psisr_aid.yaml`](file:///d:/COODING/Projects/Project%20Exibition/configs/psisr_aid.yaml) | PSISRNet (Ref) | `aid`, `patch_size: 64`, `base_filters: 64` *(note: `src/train_psisr.py` uses `128`)*, `adam`, `lr: 1e-4`, `lr_step_size: 100` |

### Key Orchestration Scripts
* [`scripts/train_all_advanced.py`](file:///d:/COODING/Projects/Project%20Exibition/scripts/train_all_advanced.py): Runs local pipeline-verification training for ColNet, UNetFormer, and FarSeg with AMP, 3-epoch linear warmup, CosineAnnealingWarmRestarts ($T_0=10, T_{\text{mult}}=2$), gradient clipping `1.0`, and early stopping (`patience=15`).
* [`scripts/export_aoi.py`](file:///d:/COODING/Projects/Project%20Exibition/scripts/export_aoi.py): Exports cloud-filtered ($\le 10\%$) Sentinel-2 L2A median composites from Google Earth Engine.
* [`scripts/sanity_check.py`](file:///d:/COODING/Projects/Project%20Exibition/scripts/sanity_check.py) & [`scripts/benchmark_advanced_methods.py`](file:///d:/COODING/Projects/Project%20Exibition/scripts/benchmark_advanced_methods.py): Hardware/package checks and parameter/latency sweeps.

---

# SECTION 13: REACT 18 + TYPESCRIPT + LEAFLET GIS FRONTEND (`frontend/`)

The web client is a **7-page Single Page Application** built with React 18, TypeScript, Vite, Tailwind CSS v4, and Leaflet GIS, communicating with FastAPI through a recursive `snake_case ↔ camelCase` transformer ([`frontend/src/utils/caseTransform.ts`](file:///d:/COODING/Projects/Project%20Exibition/frontend/src/utils/caseTransform.ts)) and Vite `/api` reverse proxy ([`frontend/vite.config.ts`](file:///d:/COODING/Projects/Project%20Exibition/frontend/vite.config.ts)).

### Full-Stack 7-Page UI Navigation Flow

<p align="center">
  <img src="asset/guide/flow_ui_navigation.svg" width="100%" alt="7-Page React 18 SPA Navigation Flow Diagram" />
</p>

* **Home (`Home.tsx`):** Pipeline summary and Sentinel-2 band specification cards.
* **Training (`Training.tsx`):** Phase 1–4 controls, hyperparameter forms, and live SVG convergence charts.
* **Inference (`Inference.tsx`):** Uploads `.tif`/`.tiff` ($\le 100\text{ MB}$) and `.png`/`.jpg` scenes; configures tile size ($256/512/1024$), overlap ($0/32/64$), and spectral indices; displays Side-by-Side or opacity-adjustable Overlay views.
* **Map (`MapView.tsx` / `AOIMap.tsx`):** Interactive bounding-box drawing over Google Satellite, ISRO Bhuvan, Esri World Imagery, or OpenStreetMap with presets (Bhopal Upper Lake, New Delhi, Kerala wetlands, Sundarbans, etc.). Exports GEE $\le 10\%$ cloud composites when authenticated or synthesizes a 13-band GeoTIFF fallback for pipeline demonstration.
* **Results (`Results.tsx`):** Split-slider comparing optical RGB vs. classified GeoTIFF, class area shares ($A_c = N_c \cdot \text{GSD}^2$, $\text{share}_c = N_c / \sum_k N_k$, Eq. 41), and direct CRS-preserving GeoTIFF download (`X = a·col + b·row + c`, `Y = d·col + e·row + f`, Eq. 42).
* **C++ Demo (`CppDemo.tsx`):** Triggers `/api/cpp-engine/run` and displays 7 OOP paradigm diagnostics.
* **Super-Resolution (`SuperResolution.tsx`):** Interactive $1\times / 4\times / 8\times$ slider across 30 AID categories. *(Paper §6.2 clarification: benchmark tables displayed on this page and returned by `/api/sr` are reference values published for Sharma et al. [1], labeled as such, not local PSISRNet measurements.)*

---

# SECTION 14: EXPERIMENTAL SETUP, LOCAL BENCHMARKS & SCIENTIFIC INTEGRITY AUDIT

All local experiments were executed on a single **NVIDIA GeForce RTX 5050 Laptop GPU (8 GB VRAM)** with **PyTorch 2.11 (CUDA 12.8)**, **TorchGeo**, **segmentation_models_pytorch**, **Kornia**, **rasterio**, **GDAL**, and **torchmetrics** (Paper Table 2).

## 14.1 Segmentation Phases Summary (Paper Table 7)

| Phase | Dataset | Model | Metric | Target | Recorded | Scientific Caveat (Paper §6.1) |
| :---: | :--- | :--- | :--- | :---: | :---: | :--- |
| **1** | EuroSAT | SimpleCNN | Accuracy | $> 90\%$ | **$> 93\%$** | Sanity check for 13-band ingestion |
| **2** | DeepGlobe | U-Net (3 ch) | mIoU | $> 0.45$ | **$> 0.52$** | Ignore index 6 ("Unknown") |
| **3** | SEN12MS | U-Net (16 ch) | mIoU | $> 0.70$ | **$> 0.74$** *(74.2% in UI)* | Not yet confirmed on held-out real scenes; saved checkpoint (0.9695) excluded due to synthetic SEN12MS path; not a controlled ablation vs. Phase 2 |
| **4** | Earth Engine AOIs | Phase 3 ckpt (tiled) | Time / tile | $< 1.5\text{ s}$ | **$< 1.5\text{ s}$** | Hardware profile not recorded; demo AOI rasters were synthesized |

## 14.2 Local PSISRNet Benchmark on AID (Paper Table 8)
Trained on AID ($8{,}000$ train / $2{,}000$ val stratified split, $64\times 64$ LR $\rightarrow 512\times 512$ HR, $F=128$, **22,910,345 parameters**, Adam `lr=1e-4`, `step_size=100` so LR did not decay over 100 epochs, batch size 8, CUDA AMP, **Best Val Loss = 0.0142**):

| Scale Factor | Output Resolution | Local PSNR (dB, Y-channel $[0, 255]$) | Local SSIM |
| :---: | :---: | :---: | :---: |
| **$2\times$** | $128 \times 128$ | **26.44 dB** | **0.9195** |
| **$4\times$** | $256 \times 256$ | **24.10 dB** | **0.8905** |
| **$8\times$** | $512 \times 512$ | **22.93 dB** | **0.8255** |

> [!NOTE]
> **Comparison Against Published Literature (Paper §6.2):**  
> These local measurements are lower than those published by Sharma et al. [1] because datasets, downsampling protocols, and evaluation protocols differ. Local baselines (Bicubic, SRCNN, RCAN) have not yet been measured under the same protocol, so no claim of outperforming them is made.

## 14.3 Local Pipeline-Verification Runs: ColNet, UNetFormer & FarSeg (Paper Tables 6 & 9)
Total wall-clock time across all three runs on the RTX 5050 Laptop GPU was **2 min 44 s** (batch size 4, AdamW $\lambda=10^{-4}$, 3-epoch warmup + Cosine Warm Restarts $T_0=10, T_{\text{mult}}=2$, grad clip `1.0`, patience `15`):

| Model | Task | Params | LR | Epochs Run | Time / Epoch | Best Val Loss | Key Metric | Interpretation |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| **ColNet** | SR + 30-cls Seg | 2.14 M | `1e-4` | 50 / 50 | 1.1 s *(1:18)* | **4.0788** | $8\times$ PSNR: **12.31 dB**, SSIM: **0.682** | SR branch undertrained; seg targets random |
| **UNetFormer** | 30-cls Seg | 5.29 M | `2.5e-4` | 16 / 50 *(stop)* | 2.4 s *(0:50)* | **3.4062** | PixAcc: **3.34%**, mIoU: **0.14%** | At chance ($\ln 30 \approx 3.40$, $1/30 \approx 3.3\%$) |
| **FarSeg** | 30-cls Seg | 5.00 M | `2.5e-4` | 16 / 50 *(stop)* | 2.0 s *(0:35)* | **3.4040** | PixAcc: **3.37%**, mIoU: **0.14%** | At chance ($\ln 30 \approx 3.40$, $1/30 \approx 3.3\%$) |

## 14.4 Scientific Integrity Audit & Future Work Roadmap

<p align="center">
  <img src="asset/guide/limitations_roadmap_infographic.svg" width="100%" alt="Scientific Integrity Audit Limitations and Future Work Infographic" />
</p>

1. **Held-Out Real Scene Validation:** Confirm Phase 3 mIoU on held-out real Sentinel-2 scenes with per-class IoU, precision, recall, F1, and a full confusion matrix (including Indian urban regions).
2. **Real 30-Class Labels & Fixed Seeds:** Train ColNet, UNetFormer, and FarSeg on real labeled segmentation data to convergence with fixed random seeds.
3. **Uniform Protocol Baselines & Ablations:** Measure Bicubic, SRCNN, and RCAN under one shared protocol; run controlled ablations for $\frac{3}{16}$ weight expansion and 2D feather blending vs. plain tile pasting.
4. **Domain-Matched Sentinel-2 SR:** Train SR on real Sentinel-2 data with realistic sensor blur/noise degradation (noting that nominal $1.25\text{ m}$ pixel spacing after $8\times$ enlargement of $10\text{ m}$ data is an estimate, not true ground resolution).
5. **Engineering Hardening:** Add a minimum weight floor for single-tile scene outer boundaries, per-pixel uncertainty maps, DeepLabv3+/FPN benchmarks, multi-temporal change detection, API authentication/quotas, and Docker/lockfiles.

---

# SECTION 15: SYSTEM SETUP, COMMANDS & VIVA DEFENSE COMPENDIUM

## 15.1 Exact Execution Commands (Paper Code Availability)

```bash
# 1. Install Python dependencies & editable package
pip install -r requirements.txt
pip install -e .

# 2. Compile Native C++17 Engine (Optional)
cd backend && mkdir build && cd build
cmake .. && cmake --build . --config Release
cd ../..

# 3. Segmentation Phases & Tiled Inference
python src/train.py --config configs/phase3_multispectral.yaml
python src/infer.py --config configs/phase4_aoi.yaml

# 4. Progressive Super-Resolution (PSISRNet — 100 Epochs)
python src/train_psisr.py --epochs 100 --resume

# 5. Advanced Pipeline-Verification Runs (ColNet, UNetFormer, FarSeg)
python scripts/train_all_advanced.py

# 6. Start Full-Stack Web Portal
python -m uvicorn api.server:app --host 127.0.0.1 --port 8000
cd frontend && npm install && npm run dev -- --host 127.0.0.1 --port 5173
```

## 15.2 Core Viva Defense Q&As (Paper-Aligned)

1. **Q: What is the core scientific contribution of GeoSeg?**  
   **A:** Rather than proposing a novel neural layer, GeoSeg integrates 16-channel multispectral U-Net segmentation, 3→16 weight expansion, overlapping 2D feather-blended GeoTIFF export, PSISRNet super-resolution, FastAPI, React/Leaflet, and a C++17 OOP engine into one reproducible geospatial workflow.
2. **Q: Why expand `conv1` from 3 to 16 channels by averaging RGB filters and scaling by $\frac{3}{16}$?**  
   **A:** Averaging preserves learned spatial primitives (edges/Gabor textures), and multiplying by $\frac{3}{16}$ ensures that for correlated multispectral inputs $x$, $\sum_{c=0}^{15} \frac{3}{16}(W_{\text{avg}} * x) = \sum_{k=0}^{2} W_{\text{pre}}[:,k] * x$, preventing a $5.33\times$ activation blow-up into BatchNorm/ReLU.
3. **Q: Why did UNetFormer and FarSeg stop at epoch 16 with $\approx 3.40$ validation loss and $3.3\%$ pixel accuracy?**  
   **A:** Because their pipeline-verification scripts drew 30-class targets uniformly at random. For 30 equiprobable classes, the theoretical cross-entropy floor is $\ln(30) \approx 3.401$ and chance accuracy is $1/30 \approx 3.33\%$. Early stopping triggered cleanly, verifying end-to-end training code without claiming real-label accuracy.
4. **Q: Why are local PSISRNet PSNR values ($26.44 / 24.10 / 22.93\text{ dB}$) different from the $38.47\text{ dB}$ reference shown in the web viewer?**  
   **A:** $26.44 / 24.10 / 22.93\text{ dB}$ are our actual measured local AID validation results ($F=128$, 100 epochs, val loss `0.0142`), whereas $38.47\text{ dB}$ / $0.9592$ SSIM are reference numbers from the published Sharma et al. [1] paper under their protocol.
5. **Q: Does $8\times$ super-resolution of $10\text{ m}$ Sentinel-2 imagery give true $1.25\text{ m}$ ground resolution?**  
   **A:** No. $1.25\text{ m}$ is nominal pixel spacing estimated from $10\text{ m}$ measurements; super-resolution cannot physically recover information the sensor never captured.
6. **Q: How does GeoSeg prevent spatial leakage and tile boundary seams?**  
   **A:** Spatial leakage is prevented in SEN12MS via scene-level grouping (`ROIs<season>_<scene_id>`, 80/20 split by scene). Tile seams are eliminated via $W_{\text{2D}}(y,x) = w_{\text{1D}}(y) w_{\text{1D}}(x)$ linear feather blending where adjacent overlap weights sum to $1.0$.

## 15.3 Key Academic References (Paper Bibliography)
* **[1]** A. Sharma et al., *"Enhanced satellite image resolution with a residual network and correlation filter,"* *Chemometrics and Intelligent Laboratory Systems*, vol. 256, 105277, 2025. DOI: `10.1016/j.chemolab.2024.105277`.
* **[2]** M. Drusch et al., *"Sentinel-2: ESA's optical high-resolution mission for GMES operational services,"* *Remote Sens. Environ.*, 120, pp. 25–36, 2012.
* **[3–5]** Tucker (1979, NDVI); McFeeters (1996, NDWI); Zha et al. (2003, NDBI).
* **[7, 12, 13, 41]** Helber et al. (EuroSAT, 2019); Schmitt et al. (SEN12MS, 2019); Demir et al. (DeepGlobe, 2018); Xia et al. (AID, 2017).
* **[9, 10, 14]** Ronneberger et al. (U-Net, MICCAI 2015); He et al. (ResNet, CVPR 2016); Iakubovskii (SMP, 2019).
* **[32, 33, 34]** Wang et al. (UNetFormer, ISPRS 2022); Zheng et al. (FarSeg, CVPR 2020 / TPAMI 2023); Zhang et al. (ColNet, IEEE TGRS 2022).
* **[35–40, 42–43]** Milletari et al. (V-Net Dice, 2016); Salehi et al. (Tversky, 2017); Loshchilov & Hutter (AdamW, 2019; SGDR, 2017); Wang et al. (SSIM, 2004); Szegedy et al. (Label Smoothing, 2016); Gorelick et al. (Google Earth Engine, 2017); Kingma & Ba (Adam, 2015).
