# SSVEP Target Classification with O1/O2 (Arabs in Neuroscience 2024)

Research project from the Arabs in Neuroscience Summer School (American University in Cairo, September 2024), where it was awarded **1st place**. The question: how well can a 12-target SSVEP speller be classified using only the two occipital channels O1 and O2, and how much does the frequency resolution of the features matter?

## Approach

1. **Data:** a public 12-target SSVEP benchmark dataset (frequencies from about 9.25 to 14.75 Hz)
2. **Preprocessing:** Butterworth band-pass filtering (zero-phase `filtfilt`)
3. **Features:** normalized FFT magnitude at each target frequency, at 0.25 Hz and 0.5 Hz resolution
4. **Channel sets compared:** O1 only, O2 only, and O1 + O2
5. **Classifiers:** Random Forest, SVM (RBF kernel), and a soft-voting ensemble of both

## Results

Accuracy on a held-out 20% test split (12 classes, chance level about 8%):

| Features | Random Forest | SVM | Voting |
|----------|--------------:|----:|-------:|
| O1, 0.25 Hz | 66.7% | 68.6% | 72.8% |
| O2, 0.25 Hz | 67.5% | 64.7% | 66.1% |
| O1 + O2, 0.25 Hz | 69.2% | 70.8% | 71.5% |
| O1, 0.5 Hz | 70.0% | 70.7% | **74.2%** |
| O2, 0.5 Hz | 68.3% | 64.2% | 68.3% |
| O1 + O2, 0.5 Hz | 70.5% | 70.6% | 73.6% |

The voting ensemble was best in most settings, and two occipital channels alone already gave close to 3 in 4 correct out of 12 targets. This work led into my later single-channel SSVEP study (IEEE ICEENG 2025).

## Files

| File | What it does |
|------|--------------|
| `wholeO1O2.ipynb` | Filtering, FFT feature extraction, and per-target spectrum plots for O1 and O2 |
| `trial_iteration.ipynb` | Trial-by-trial feature table, RF / SVM / voting classifiers, confusion matrix, and the comparison chart |
| `Optimization.pptx` | Presentation slides |

## Requirements

Python 3.9+, `numpy`, `pandas`, `scipy`, `scikit-learn`, `matplotlib`, `seaborn`. File paths in the notebooks point to my local folders, so update them to your copy of the dataset.

## Author

Ahmed M. Gharib, biomedical engineer working on EEG, EMG and IMU systems. More of my work: [github.com/Gharib23](https://github.com/Gharib23)
