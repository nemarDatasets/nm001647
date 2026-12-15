[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001647-blue)](https://doi.org/10.82901/nemar.nm001647)

This derivative contains four-channel surface EMG time series from 54 participants during standing, motor imagery and virtual reality, converted to BDF from Zenodo record 22643845.

# The Effects of Cognitive–Perceptual Style on the Multilevel  Organization of Postural Control During Motor Imagery and Immersive Virtual Reality

Source registry title: The Effects of Cognitive–Perceptual Style on the Multilevel  Organization of Postural Control During Motor Imagery and Immersive Virtual Reality. Pinned release: https://doi.org/10.5281/zenodo.22643845, https://zenodo.org/records/22643845. Creators: Iskarevskii, Grigorii; Vinogradova, Elizaveta; Afanevich, Ivan; Ogarkov, Vladislav; Nikulina, Margarita; Zyuzya, Ekaterina; Fedianin, Artur; Onishchenko, Dmitry; Baltin, Maxim. License: CC-BY-4.0.

The source metadata lists 55 participants, but explicitly marks one participant as having no EMG; all 54 participants with deposited EMG are included. All 216 compressed EMG tables in extended-dataset.zip are converted, with four trials per participant. Source MIV identifiers retain identity across tasks. meta.xlsx and stability.xlsx are omitted; demographics, free-text notes and stabilometry summaries are not redistributed. The source identifies the omitted participant as MIV42 with no EMG; there is no missing source EMG file for that participant. The Unity project and compiled simulator archives (I fall in VR Unity Project.zip and build I fall in VR.zip) are not included. No EMG recording is omitted.

Task key: OE maps to eyesopen (standing with eyes open); CE to eyesclosed (standing with eyes closed); MI to motorimagery (imagining free fall); VR to virtualreality (a virtual-reality fall simulation). Labels come from source filenames and the linked paper. No source experimental markers are supplied; the events tables identify conversion padding only.

Channels preserve the source columns Sol, GM, GL and TA: soleus, gastrocnemius medialis, gastrocnemius lateralis and tibialis anterior, respectively, on the dominant leg. The acquisition and deposited sampling frequency is 2148 Hz, documented by both the record and paper. Physical units are not specified in the source tables or record, so units are n/a; numeric values are retained without assuming volts or microvolts. One participant has a disconnected TA channel filled with constant 1 by the source; those original values are retained and the channel is marked bad in each affected channels table.

All original samples are retained; recordings vary in length and are not truncated to the paper's 60-second analysis window. The source calls the deposited signals raw; this release is marked derivative because of conversion padding. Signals are stored in 24-bit BDF with the original unspecified physical units (n/a), without voltage scaling. Maximum absolute quantization error is 2.61382625e-07 in source numeric units.

BDF data records span 0.25 seconds (537 samples). Each file's final record is zero-padded when necessary, adding less than 0.25 seconds. Padding intervals are explicitly marked conversionpadding in events.tsv and must be excluded from analysis. Original sample counts and padding counts are supplied in the sidecars. Header-measured total duration is 3.665208333 hours; subtracting the 0.004737353 padding hours gives 3.660470981 hours of real source signal. All 216 converted BDF files have distinct MD5 checksums.

No filtering, resampling or normalization is added. The paper's 30–400 Hz filtering, notch filtering, rectification and smoothing describe downstream analysis; these analysis steps are not added by this conversion.

Ethics approval quoted exactly from the paper: "The study was conducted in accordance with the Declaration of Helsinki and was approved by the local Bioethics Committee of the Sirius Science and Technology University at its meeting on 11 June 2025." The paper identifies this exact Zenodo record in its Data Availability Statement. Paper: https://doi.org/10.3390/bs16101907.
A sanitized NeuralReport QC summary is provided under derivatives/neuralreport/. These describe conversion QC, not additional source measurements.

The generated NeuralReport HTML visualization is omitted from this release; the JSON QC summary and report metadata are retained.
