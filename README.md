# EAD-QC: Error-Aware Decoding with Query Competition for Underwater Instance Segmentation

## 📚 Introduction

Official implementation of **EAD-QC**, an error-aware decoding framework that leverages query competition to distinguish background leakage from neighbor intrusion in underwater instance segmentation.

## 📖 Abstract

Low contrast in underwater images can obscure the boundary between adjacent objects while leaving their combined outline visible. A predicted mask may then include both background and part of a neighboring object. Binary mask supervision assigns the same negative label to both, even though separating the objects requires evidence of instance identity. We propose error-aware decoding with query competition for underwater instance segmentation. At each pixel, the strongest confidence-weighted response from another query splits the target mask probability between two spatial priors. Weak competition directs one expert toward possible background leakage. Strong competition directs another toward possible neighbor intrusion. A third expert recovers missing regions. A learned router combines their spatial corrections and query updates. On masks containing both errors, the first expert selects a larger share of background pixels and the second a larger share of neighboring-instance pixels at all four selection budgets. On the 4,628-image Underwater Image Instance Segmentation benchmark, our method achieves 37.0 mask mean average precision, compared with 30.9 for the baseline and 35.8 without query competition. On the 10,632-image Underwater Salient Instance Segmentation benchmark, it achieves 51.7 and 67.9 in the multi-class and class-agnostic settings, respectively.

## 🏗️ Architecture

![EAD-QC Framework](framework.png)
