# Hi, I'm Rezvan Rezaei 👋

Computer vision researcher seeking a PhD, working on industrial inspection and anomaly detection, vision-language models, medical imaging, robot vision, and 3D reconstruction.

## Research interests

- Industrial visual inspection and unsupervised anomaly detection
- Vision-language models for vision tasks
- Medical image segmentation and explainable AI
- Robot vision and vision-guided grasping
- Multi-view 3D reconstruction and 3D inspection

## Projects

| Project | What it is | Key measured result |
| --- | --- | --- |
| [industrial-defect-detection](https://github.com/rezvan1990/industrial-defect-detection) · [Space](https://huggingface.co/spaces/rezvan1990/industrial-defect-detection) | Unsupervised defect detection on MVTec AD: PatchCore vs an autoencoder, plus a FastAPI inspection service, Gradio demo, and Streamlit desk. | PatchCore image AUROC **0.978** (CPU) |
| [clip-defect-search](https://github.com/rezvan1990/clip-defect-search) · [Space](https://huggingface.co/spaces/rezvan1990/clip-defect-search) | Text-guided industrial defect search with CLIP on MVTec AD, with a small QC API, demo, and dashboard. | Zero-shot image AUROC **0.810**, Hit@10 **0.838** |
| [brain-tumor-gradcam](https://github.com/rezvan1990/brain-tumor-gradcam) · [Space](https://huggingface.co/spaces/rezvan1990/brain-tumor-gradcam) | 2D U-Net segmentation, MRI sequence ablation, and Grad-CAM on co-registered glioblastoma MRI. Research demo, not for clinical use. | Whole-tumor Dice **0.862** |
| [robot-vision-grasping](https://github.com/rezvan1990/robot-vision-grasping) · [Space](https://huggingface.co/spaces/rezvan1990/robot-vision-grasping) | Vision-guided top-down grasping with a Franka Panda in PyBullet: depth segmentation, antipodal and learned grasp scores. | Pick success **0.920** (antipodal) |
| [3d-reconstruction-inspection](https://github.com/rezvan1990/3d-reconstruction-inspection) · [Space](https://huggingface.co/spaces/rezvan1990/3d-reconstruction-inspection) | CPU multi-view 3D reconstruction on ETH3D (plane-sweep stereo + Depth Anything fusion) and scan-to-reference 3D inspection with robust registration. | F-score **0.518** at 20 mm vs laser scan; 3 mm dent found **8/8**, 0 false alarms |

## Tools

Python, PyTorch, OpenCV, FastAPI, Docker, GitHub Actions, PyBullet

## Contact

- LinkedIn: [linkedin.com/in/rezvan-rezaei](https://www.linkedin.com/in/rezvan-rezaei/)
- Email: Rezvan.ca90@gmail.com
