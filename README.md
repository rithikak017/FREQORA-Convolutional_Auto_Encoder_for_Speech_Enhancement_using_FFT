# Freqora_Convolutional_Auto_Encoder_for_Speech_Enhancement_using_FFT

## Overview

Speech recorded in real-world environments is often degraded by background noise, filtering and reverberation, which reduces both speech quality and intelligibility. Speech enhancement aims to recover the original clean speech from its degraded version while preserving the important characteristics of the voice.

This project combines frequency-domain signal processing with deep learning. The degraded audio is first converted into its frequency-domain representation using the Fast Fourier Transform (FFT). A Convolutional Autoencoder, made of an encoder and a decoder, then learns the mapping between degraded and clean speech spectra and estimates the clean magnitude spectrum. The phase of the degraded input is retained, and the enhanced audio is reconstructed using the Inverse FFT.

The model is trained using the Adam optimizer with Mean Squared Error (MSE) as the loss function. Its performance is evaluated using Character Error Rate (CER) to measure speech intelligibility, along with qualitative comparisons of the reconstructed audio and spectrograms.

The goal is a lightweight and effective solution for recovering speech under different acoustic degradation conditions.

## Future Scope: Live Speech Enhancement

Once the baseline model is working, we plan to extend it into a live voice enhancement system:

- Speak into the microphone with background noise playing, and hear the cleaned audio played back almost instantly.
- A simple interactive interface with an Original / Enhanced toggle and a before/after spectrogram view.
- A lightweight, low-latency model so processing feels close to real time on a normal laptop.
- Testing on different real-world noises such as fans, traffic and canteen chatter, and on recordings from real microphones.
- Further extension towards hearing aids, where the model separates the voice from background noise and boosts only the speech, making conversation clearer in noisy places.
