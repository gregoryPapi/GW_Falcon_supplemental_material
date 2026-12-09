# GW Falcon ΙΙ supplemental material

Next-generation gravitational-wave (GW) observatories such as the Einstein Telescope (ET) and Cosmic Explorer (CE) are expected to detect binary neutron star (BNS) and neutron star--black hole (NSBH) inspirals with high signal-to-noise ratios and long in-band durations, making systematic pre-merger alerts increasingly realistic for multimessenger astronomy. In this work, we extend our previously developed feature-driven early-warning framework to coincident observations in networks of next-generation detectors. The resulting methodology, denoted \texttt{GW-FALCON II}, constructs multi-detector datasets from coincident observational time windows containing simulated partial-inspiral signals embedded in colored Gaussian noise, together with corresponding noise-only samples, %partial-inspiral signal segments embedded in colored Gaussian noise generated from ET and CE design power spectral densities, extracts detector-specific statistical, temporal, and spectral features, and combines them into unified network-level inputs for compact feed-forward artificial neural networks (ANNs). In parallel, we develop dedicated regression ANNs to estimate the residual time to merger using detector-frame chirp-mass information taken from the injected source parameters. We demonstrate the method on BNS and NSBH populations across ET+CE, CE+CE, and ET+CE+CE detector-network configurations. The resulting classifiers achieve consistently strong performance, with test accuracies better than $97\%$ for BNS and above $98\%$ for NSBH, while maintaining false-alarm probabilities (FAPs) below $1\%$. The time-to-merger ANN models are trained separately for different $f_{\mathrm{max}}$ datasets, so that each model learns the mapping between the detector-frame chirp mass $\mathcal{M}_{c,\mathrm{det}}$ and the corresponding residual time to merger $\Delta t$ measured from the waveform frequency cutoff associated with that dataset. In this way, the models reproduce the $\Delta t(\mathcal{M}_{c,\mathrm{det}})$ relation established in this work, achieving median absolute relative errors below $1.41\%$ for BNS and $2.88\%$ for NSBH on the corresponding test sets, with model-dependent $90\%$ intervals contained within $[0.04,3.59]\%$ and $[0.11,10.25]\%$, respectively, and maximum deviations of $7.93\%$ and $19.27\%$. These results demonstrate the potential of feature-based multi-detector inference for computationally efficient early-warning detection, complemented by residual-time-to-merger estimation at the investigated inspiral stages. To the best of our knowledge, this work presents the first deep-learning framework for early-warning BNS and NSBH detection in next-generation GW detector networks that integrates feature-based classification of coincident detector strain data with a dedicated residual-time-to-merger regression stage in a unified workflow.

### Repository Overview
This repository contains supplementary material for the GW-FALCON II paper (https://arxiv.org/abs/2612.08908), supporting the findings presented in the study.

### Contact
For any questions, feel free to contact us via email at gpapigki@auth.gr, g.vardakas@uoi.gr and niksterg@auth.gr


### Citation
If you find this work useful in your research, please cite our paper as:
```
@article{papigkiotis2026enhancedfeaturedrivenframeworkearly,
      title={An Enhanced Feature-Driven Framework for Early Detection and Time-to-Merger Estimation of BNS and NSBH Inspirals in Next-Generation GW Detector Networks}, 
      author={Grigorios Papigkiotis and Georgios Vardakas and Nikolaos Stergioulas},
      year={2026},
      eprint={2612.08908},
      archivePrefix={arXiv},
      primaryClass={astro-ph.HE},
      url={https://arxiv.org/abs/2612.08908}, 
}
```





