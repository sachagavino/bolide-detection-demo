# bolide-detection-demo

**Anomaly Detection in GOES GLM Lightning Data: A Prototype Bolide Classifier**

A simplified, independently developed prototype of a bolide (bright meteor) detection pipeline 
using data from NOAA's GOES Geostationary Lightning Mapper. This project demonstrates the 
core methodology described in 
[Smith et al. (2021)](https://doi.org/10.1016/j.icarus.2021.114576) — the paper behind NASA's 
[Asteroid Threat Assessment Project bolide catalog](https://neo-bolide.ndc.nasa.gov).

## What This Does

The GLM instruments aboard GOES weather satellites detect millions of lightning events per day. 
Hidden in this data are rare bolide events — bright meteors produced by small asteroids 
entering Earth's atmosphere. This notebook implements a simplified version of the detection pipeline:

1. **Downloads** raw GLM Level 2 data from NOAA's public AWS archive
2. **Clusters** individual optical detections into discrete events
3. **Extracts features** that distinguish bolides from lightning (track linearity, light curve shape, energy profile)
4. **Trains a Random Forest classifier** to identify bolide candidates
5. **Evaluates** with appropriate metrics for extreme class imbalance (precision/recall, not accuracy)

## Repository Structure

```
bolide-detection-demo/
├── bolide_detection_demo.ipynb    # Main analysis notebook
├── README.md
├── requirements.txt
├── data/                          # Downloaded data (not tracked by git)
│   └── glm_l2/
├── figures/                       # Generated plots
└── LICENSE
```

## Quick Start

```bash
git clone https://github.com/username/bolide-detection-demo.git
cd bolide-detection-demo
pip install -r requirements.txt
jupyter notebook bolide_detection_demo.ipynb
```

## Requirements

- Python ≥ 3.9
- See `requirements.txt` for full dependency list

## Data Sources

All data used in this project is publicly available:

- **Confirmed bolide catalog:** [neo-bolide.ndc.nasa.gov](https://neo-bolide.ndc.nasa.gov) 
  via the [`bolides`](https://github.com/SETI/bolides) Python package
- **Raw GLM Level 2 data:** NOAA AWS S3 bucket `noaa-goes16` 
  via [`goes2go`](https://github.com/blaylockbk/goes2go)

## References

- Smith, J.C. et al. (2021). "An automated bolide detection pipeline for GOES GLM." *Icarus*, 368, 114576.
- [SETI/GOES-bolide-detection](https://github.com/SETI/GOES-bolide-detection) — Production pipeline documentation
- [SETI/bolides](https://github.com/SETI/bolides) — Community bolide analysis package

## License

MIT
