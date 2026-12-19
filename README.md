# AI-Based PCB Defect Detection Using YOLO12n

## Overview
An AI-powered Printed Circuit Board (PCB) inspection system developed using YOLO12n and the DeepPCB dataset to detect and localize manufacturing defects.

This project combines deep learning-based defect detection with FPGA-oriented accelerator research using Verilog MAC architectures and INT8 quantization analysis.

## Objectives
- Automated PCB defect detection and localization.
- Evaluate detection performance using Precision, Recall, F1-score, and mAP.
- Investigate INT8 quantization and its effect on detection performance.
- Design and simulate Verilog-based Multiply-Accumulate (MAC) architectures.
- Analyze hardware resource utilization for FPGA-oriented implementation.
- Develop an interactive industrial PCB inspection dashboard.

## Defect Classes
The system detects six PCB defect categories:

1. Missing Hole
2. Mouse Bite
3. Open Circuit
4. Short
5. Spur
6. Spurious Copper

## Technologies
- YOLO12n
- Python
- PyTorch
- Ultralytics
- Google Colab
- Verilog HDL
- Icarus Verilog
- GTKWave
- Gradio
- FPGA synthesis tools

## Methodology
1. Dataset preparation using DeepPCB.
2. YOLO12n model training and evaluation.
3. PCB image inference and defect localization.
4. Performance analysis using detection metrics.
5. INT8 quantization analysis.
6. Verilog MAC accelerator design and simulation.
7. FPGA-oriented resource utilization analysis.
8. Dashboard development for visual inspection.

## FPGA-Oriented Accelerator Research
The project explores MAC-based hardware acceleration architectures and evaluates their simulated behavior and resource utilization.

The accelerator-level study does not represent a complete YOLO12n CNN implementation on a physical FPGA.

## Applications
- Automated PCB quality inspection
- Electronic manufacturing defect analysis
- AI-assisted industrial inspection
- FPGA-oriented edge AI research

## Future Scope
- Real-time PCB inspection
- FPGA-based CNN acceleration
- Improved false-positive reduction
- Hardware-software integration
- Industrial deployment

## Project Status
Academic research prototype.

## Author
Harshitha H. C.

GitHub: https://github.com/harshithahc2004-oss

## Disclaimer
This project is intended for academic and research purposes. Dataset and third-party software licenses must be respected.
