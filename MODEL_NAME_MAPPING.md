# Model Name Mapping

This file maps the internal prediction filenames used in the research release to the corresponding model names used in the manuscript.

| Internal prediction filename | Manuscript model name |
|---|---|
| `y_pred_matchedunet_run*.npy` | UNet (matched Pre-processing) |
| `y_pred_modelunet_run*.npy` | UNet(old) |
| `y_pred_modelResUnet_run*.npy` | ResUNet |
| `y_pred_modelDAG+cbam_run*.npy` | Attention ResUNet |
| `y_pred_modelDAG+stemfusion_run*.npy` | Fusion ResUNet |
| `y_pred_modelDAG+gatefusion_run*.npy` | AIN-Net |
| `y_pred_dagBhum.npy` | Attention ResUNet |
| `y_pred_dagDhum.npy` | Fusion ResUNet |
| `y_pred_dagEhum.npy` | AIN-Net |

The `run*` notation represents the repeated run-specific prediction files (e.g., run 1, run 2, and run 3) associated with the same model configuration.
