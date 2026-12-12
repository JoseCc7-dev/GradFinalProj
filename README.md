AlexNet: ReLU vs. GoLU on CIFAR-10

This Colab notebook trains an AlexNet-style CNN on CIFAR-10 three times, changing only the activation function. ReLU is the baseline from AlexNet (2012), 
GoLU is the modification from Gompertz Linear Units (NeurIPS 2025), and GELU is a control. Each activation is trained on three seeds for 30 epochs.

How to run -
Open AlexNet_vs_GoLU_CIFAR10.ipynb in Colab, switch to a GPU runtime (Runtime → Change runtime type), and run all cells. 
Setting SAVE_TO_DRIVE = True keeps results safe if Colab disconnects. The full run takes about 40 minutes on an L4 and about an hour on a T4. 
Finished runs are saved as they complete and skipped on a re-run, so an interrupted session picks up where it stopped.

Results
GoLU averaged 84.31% test accuracy, 1.18 points below ReLU's 85.49%, and was lower on every seed. 
GELU did best at 86.04%. GoLU was also slower, at 10.6 seconds per epoch against about 7.5 for the other two, because it runs as plain PyTorch code rather than a fused kernel.

Outputs
Everything is saved to outputs/. Per-run training histories go in runs/, the results table in summary.csv and summary.md, and all the plots in figures/.
